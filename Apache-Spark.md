1. What operations RDD support?  
Action helps in bringing back the data from RDD to **the local machine**. An action’s execution is the result of all previously created transformations.  
Transformations are functions applied on RDD, resulting into another RDD. It does **not execute** until an action occurs.
2. Caching  
Spark also supports pulling data sets into a **cluster-wide in-memory cache**. This is very useful when data is accessed **repeatedly**, such as when querying a small “hot” dataset or when running an **iterative algorithm like PageRank**. As a simple example, let’s mark our linesWithSpark dataset to be cached:linesWithSpark.cache()
3. RDD  
Resilient distributed dataset (RDD), which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel. 