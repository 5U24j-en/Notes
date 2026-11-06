

![](../attachments/Pasted%20image%2020261008174805.png)

### Workflow vs Pipelines

- Workflows are orchestrating the Pipelines itself
- A Pipeline is like a mini job , DAGs of a layer like silver ,gold , bronze
- A Pipeline is a data-processing system that defines and manages transformations and dependencies between datasets/tables. It can be executed as a task within a Workflow

### TASKS

- Tasks belong primarily to the **Workflow/Job**
- There can be parallel Tasks


### Hands - On

- Folder  created in Workspace - File Structure: 
		- `databricks_jobs`
			- `basic`
				- ` Notebook A `
				- ` Notebook B `
				- ` Notebook C `

- Create Job from UI
	- Add Task A -  ` path - Notebook A`
		- ![](../attachments/Pasted%20image%2020261008182128.png)
		- Adding Retries 
		- ![](../attachments/Pasted%20image%2020261008182227.png)

	- Add `Task-B` - ` path Notebook 2 `
		- ![](../attachments/Pasted%20image%2020261008182653.png)
		
		- ##### Depends On - `Task A`
			- Depends On means when `Task B ` will be triggered
			- `Task B` will be depend on `Task A`

		- ##### Dependencies - ` All Succeeded `
			- The outcome of the depended task
			- When ` Task A ` is completed successfully then ` Task B ` will run
			- We can create can dependencies
			- Add custom as well
			- ![](../attachments/Pasted%20image%2020261008183303.png)

	- Add ` Task C ` 
		- ![](../attachments/Pasted%20image%2020261008183527.png)
		- ` Task C` depends on `Task - A` 

- Running the Job
	- ![](../attachments/Pasted%20image%2020261008183743.png)


### If Conditions

- We can add conditions that after ` Task A ` , only ` Task B ` should run if it is a Weekend and only ` Task C ` should run if it is a Weekday
- ![925](../attachments/Pasted%20image%2020261012092919.png)
- ![](../attachments/Pasted%20image%2020261019173615.png)
- ![](../attachments/Pasted%20image%2020261019175356.png)
- Task C
- ![1600](../attachments/Screenshot%20from%202026-10-19%2017-55-15.png)

### Loops

- ![814](../attachments/Pasted%20image%2020261026174154.png)

### Dynamic Values

- Reference: https://learn.microsoft.com/en-us/azure/databricks/jobs/task-values
- First we create a **Notebook X** , as the first Task
- Code
```python
df = spark.createDataFrame([("James", 40), ("Sally", 35 ), ("Jeff", 35)], ["name", "age"])
total_records = df.count()
```

- **USE CASE:** We need to output variable **` total_records `**  parameterized so that this variable can be passed to another notebook
- #### Databricks Utilities
	- To pass variable from 1 task / notebook to another we use  ` dbutils.jobs.taskValues.set("total_records", total_records) `

- CODE
```python

df = spark.createDataFrame([("James", 40), ("Sally", 35 ), ("Jeff", 35)], ["name", "age"])
total_records = df.count()
dbutils.jobs.taskValues.set(key = "total_records", value = total_records)

```


- #### Creating Parameters / Widgets
	- Created a new notebook - **Notebook Y**
	- ![](../attachments/Pasted%20image%2020261026181824.png)
	- ` dbutils.widgets.text( <paramter name> , "")  ` -  Similar to ` dbutils.widgets.text("parameter 1", "") `
	- ` dbutils.widgets.get(< parameter name >) ` - Will display the parameter 
	- ![](../attachments/Pasted%20image%2020261026182530.png)
	- ` dbutils.widgets.text( <paramter name> , "")  `  - this will create and empty box where we can add any string , ` .text `   means string.

- ![](../attachments/Pasted%20image%2020261104115219.png)


### Job Configured

- **Task_X = Notebook-X**
- **Task_Y = Notebook-Y**
- **Task_Z = Notebook-Z**

- ![](../attachments/Screenshot%20from%202026-11-04%2011-54-39.png)

- #### Accessing the Parameter directly through Notebook

	- First we set the parameter in first task - **`  dbutils.jobs.taskValues.set(key = "total_records", value = total_records) `**
	
	- #### Notebook Z - Accessing the Parameter Directly in the Notebook ( No Jobs , Not Dynamically )
		- **` dbutils.jobs.taskValues.get( " Task_X ", "total_records" ) `**

- #### Dynamic Parameters through Jobs

	- ![](../attachments/Screenshot%20from%202026-11-04%2011-58-32.png)
	- **Dynamic Value** -  ` {{tasks.Task_X.values.total_records}} `

- #### JOB YAML

```yaml
resources:
  jobs:
    dynamic_values_job:
      name: dynamic_values_job

      tasks:
        - task_key: Task_X
          notebook_task:
            notebook_path: /Workspace/Users/surajnair3840@gmail.com/databricks_jobs/dynamic_values/Notebook X
            source: WORKSPACE

        - task_key: Task_Y
          depends_on:
            - task_key: Task_X
          notebook_task:
            notebook_path: /Workspace/Users/surajnair3840@gmail.com/databricks_jobs/dynamic_values/Notebook Y
            base_parameters:
              records_processed: "{{tasks.Task_X.values.total_records}}"
            source: WORKSPACE

        - task_key: Task_Z
          depends_on:
            - task_key: Task_X
          notebook_task:
            notebook_path: /Workspace/Users/surajnair3840@gmail.com/databricks_jobs/dynamic_values/Notebook Z
            source: WORKSPACE

      queue:
        enabled: true

      performance_target: PERFORMANCE_OPTIMIZED
```



### Dynamic Parameterize with SQL files

### Alerts

