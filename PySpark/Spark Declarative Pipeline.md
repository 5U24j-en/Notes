
- Traditional Spark code used to focus on optimizing the JOB like manually creating partitions , coalescing data ,  caching tables  and  tuning performance
- Declarative pipelines handle these optimizations automatically.
- Auto CDC can help handle operation SCD Type 2

## Flows

- A flow is the foundational data processing concept in SDP which supports both streaming and batch semantics
- A flow reads data from a sources , applies user defined processing logic and write the result into a target dataset.

## Dataset

- A dataset is a query-able object that's the output of the flows within a pipeline

## Pipelines

- A pipeline can contain one or more flows, streaming tables and materialized views. 
- It is basically a DAG of all the components

## Streaming Table

- Unity catalog managed table that is also a streaming target for Lakeflow SDP

## Materialized View

- Unity catalog managed table that has a  batch Target
- A materialized view is a declarative pipeline object, it includes a query that defines it, a flow to update and the cached results for fast access
- A materialized view
	- Tracks changes in upstream data.
	- On trigger, incrementally processes the changed data and applies the necessary transformations.
	- Maintains the output table, in sync with the source data, based on a specified refresh interval
- Documentation: https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/materialized-views
- #### CODE
```python
from pyspark import pipelines as dp
import pyspark.sql.functions as F
from utilities import utils

@dp.materialized_view
def src_sales():
	df = spark.read.table("sdp_catalog.source.sales")
	df = df.withColumn("date", F.to_date(F.col("date"), "MM-dd-yyyy"))
	return df
```
- #### Flow 
	- Read >>> Transform >>> Materialized View (Output) 
- You don't need to specify the write command as the decorator itself will write it 
- The Decorator defines the Output
```python
from pyspark import pipelines as dp
import pyspark.sql.functions as F
from utilities import utils


# Materialized View
@dp.materialized_view
def src_sales():
	df = spark.read.table("sdp_catalog.source.sales")
	df = df.withColumn("date", F.to_date(F.col("date"), "MM-dd-yyyy"))
	return df

# Materialized View ( Reffering to another materialized view)
@dp.materialized_view(name = "enr_sales")
def enr_sales():
	df = spark.read.table("src_sales")
	df = df.withColumn("revenue", F.col("revenue")* 1.05)
	return df

# Materialized View ( Reffering to another materialized view )
@dp.materialized_view(name = "cur_sales")
def cur_sales():
	df = spark.read.table("enr_sales")
	df = df.groupBy("date").agg(F.sum("revenue").alias("total_revenue"))
	return df
```
- Spark Creates a DAG based on this
- ![](../attachments/Pasted%20image%2020260705181303.png)
- We RUN the pipeline 
- ![](../attachments/Pasted%20image%2020260705182304.png)
- Output 
- ![](../attachments/Pasted%20image%2020260705182344.png)
- Tables created
- Now lets add new Data
```sql
  INSERT INTO sdp_catalog.source.sales VALUES
	(114, 7, 654, '2022-02-01', 1),
	(143, 8, 232, '2022-02-02', 1),
	(122, 9, 141, '2022-02-02', 2)
```
- Running the Pipeline Again
  - ![](../attachments/Pasted%20image%2020260705183237.png)
  - Now the Data is loaded incrementally

## Temporary View

- A Temporary view is a view that hold the query 
- No tables created
```python
# Temporary View
@dp.temporary_view(name = "cur_sales")
def cur_sales():
	df = spark.read.table("enr_sales")
	df = df.groupBy("date").agg(F.sum("revenue").alias("total_revenue"))
	return df
```
- ![](../attachments/Pasted%20image%2020260705181652.png)
- No tables created in schema 
## Sink

- A Data Lake , storage

## Streaming Tables ( read and write stream ) - 

`dp.table` - This is the general SDP pipeline data

```python
@dp.table(name = "src_sales_stream")
def src_sales_stream():

	df = spark.readStream.table("sdp_catalog.source.sales")
	df = df.withColumn("date", F.to_date(F.col("date"), "MM-dd-yyyy"))
	return df

# Materialized View ( Reffering to another materialized view)
@dp.table(name = "enr_sales_stream")
def enr_sales():
	df = spark.readStream.table("src_sales_stream")
	df = df.withColumn("revenue", F.col("revenue")* 1.05)
	return df

# Temporary View
@dp.materialized_view(name = "cur_sales_stream")

	def cur_sales():
	df = spark.read.table("enr_sales")
	df = df.groupBy("date").agg(F.sum("revenue").alias("total_revenue"))
	return df
```
- Groupby is a stateful transformation

## Append Flow - `dp.append_flow`



- ![](../attachments/Pasted%20image%2020260705191119.png)
- We cannot use `dp.streaming`, for tables with multiple sources as it will create table for each micro batch
- If we need a single table we need `@dp.append_flow`
- We can also directly Create an empty streaming table by
	- `dp.create_streaming_table("total_sales)`

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import *

# Creating Empty table
dp.create_streaming_table("total_sales)

# Appending North Sales to the 'total_sales' streaming table
@dp.append_flow(target = "total_sales")
def north_sales():
	df = spark.readStream.table("sdp_catalog.source.sales_north")
	return df
	
# Appending South Sales to the 'total_sales' streaming table
@dp.append_flow(target = "total_sales")
def north_sales():
	df = spark.readStream.table("sdp_catalog.source.sales_north")
	return df
```


## Auto CDC ( Only with Databricks ) - Change Data Capture

- Spark declarative pipeline can automatically implement SCD type 1 and SCD type 2

```python
from pyspark import pipelines
from pyspark.sql.functions import *


# Empty Streaming Table for SCD 1
dp.create_streaming_table("products_scd1")

# Empty Streaming Table for SCD 2
dp.create_streaming_table("products_scd2")

# We need Streaming View
@dp.temporary_view
def products_source():
	df = spark.readStream.table("sdp_catalog.source.products")
	return df

# SCD Type 2
dp.create_auto_cdc_flow(
	target = "products_scd2", # {target table}
	source = "products_source",  #{ source table } , our source table is the temporary view
	keys = ["product_id"], # Primary Key
	sequence_by = col("updated_at") # The column which identifies the expire,
	except_column_list = ["updated_at"] ,
	stored_as_scd_tyoe = "2"
)

# SCD Type 1
dp.create_auto_cdc_flow(
	target = "products_scd1", # {target table}
	source = "products_source",  #{ source table } , our source table is the temporary view
	keys = ["product_id"], # Primary Key
	sequence_by = col("updated_at") # The column which identifies the expire,
	except_column_list = ["updated_at"] ,
	stored_as_scd_tyoe = "1"
)

```

## Expectations

- Applying Data quality checks to the code.
- https://learn.microsoft.com/en-us/azure/databricks/ldp/expectations
- We can Define Rules which are the Expectations
- ![](../attachments/Pasted%20image%2020260707113959.png)
- If the record fails the Expectation , it will be **dropped** , OR **Warned** and then kept the record and the Processing continues
- If you want to stop the Flow / Pipeline , Fail Flow 
- We can create an Expectation Group
- ![](../attachments/Pasted%20image%2020260707114458.png)

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import *

rules = {
	"rule1": "product_id IS NOT NULL",
	"rule2": "updated_at IS NOT NULL"
}

@dp.table(name = "products_table")
@dp.expect_all(rules)  # expect_all IS only WARN
def products_table():
	df = spark.read.table("sdp_catalog.source.products")
	return df
```
- Warning Output
- ![](../attachments/Pasted%20image%2020260707115146.png)

```python
@dp.expect_all_or_faill(rules) # This will fail the flow
```

```python
@dp.expect_all_or_drop(rules) # This will drop the flow if expectation are not met
```

## Adding Parameters

- Create file `parameters.py`
- In Databricks -> Settings -> Parameters -> Key - Value
```python
from pyspark import pipelines as dp
import ast

list_var = spark.conf.get("tables_list") # We are getting Paramters

list_var_list = ast.literal_eval(list_var)

for i in list_var_list:
	@dp.table(name = f"table_{i}")
	def table():
		df = spark.readStream.table("sdp_catalog.source.sales")
		return df
```

- The Above code will create Multiple Tables based on the values ( i ) in the list

## Scheduling

- We need to Create  `JOB` 
- `ETL Pipeline` is just a Part of a job




