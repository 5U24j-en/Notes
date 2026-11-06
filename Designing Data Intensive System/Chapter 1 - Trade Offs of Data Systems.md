
- **Databases:** Storing data so that a application or another application can find it again later
- **Caches:** Remembering the result of an expensive operation , to speed up reads
- **Search Indexes:** Allow users to search data by Keyword or filter in various ways
- **Stream Processing:** Handles events and data changes as soon as they occur
- **Batch Processing:** Periodically crunch large amount of accumulated data.


### 2 Types of System

- **Operational System:** ( OLTP )
	- Consists of back-end services and Data Infrastructure where data is created.
	- Here applications code reads and writes the data in databases frequently  based on number of users.
- **Analytical System**: (OLAP )
	- Serves the needs for business analysts and data scientists.
	- They mainly focus on read only copy of data from operational systems and they are optimized for the types of data processing that are needed for analytics

##### Comparing charateristrics of operational and Analytical Systems 

| Property            | Operational systems (OLTP)                      | Analytical systems (OLAP)                 |
| ------------------- | ----------------------------------------------- | ----------------------------------------- |
| Main read pattern   | Point queries (fetch individual records by key) | Aggregate over large number of records    |
| Main write pattern  | Create, update, and delete individual records   | Bulk import (ETL) or event stream         |
| Human user example  | End user of web/mobile application              | Internal analyst, for decision support    |
| Machine use example | Checking if an action is authorized             | Detecting fraud/abuse patterns            |
| Type of queries     | Fixed, predefined by application                | Arbitrary, ad-hoc exploration by analysts |
| Query volume        | Lots of small queries                           | Few queries, each is complex              |
| Data represents     | Latest state of data (current point in time)    | History of events that happened over time |
| Dataset size        | Gigabytes to terabytes                          | Terabytes to petabytes                    |
