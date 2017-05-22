https://intellipaat.com/interview-question/apache-spark-interview-questions/  
1. What is Apache Spark?  
Spark is a fast, easy-to-use and flexible **data processing framework**. It has an advanced execution engine supporting cyclic data flow and **in-memory computing**. Spark can run on Hadoop, standalone or in the cloud and is capable of accessing **diverse data sources** including HDFS, HBase, Cassandra, and others.

2. Explain key features of Spark.  
Allows **Integration with Hadoop** and files included in HDFS.  
Spark has an interactive language shell as it has an independent **Scala** (the language in which Spark is written) interpreter.  
    Spark consists of **RDD**’s (Resilient Distributed Datasets), which can be **cached across** computing nodes in a cluster.  
    Spark supports multiple analytic tools that are used for **interactive query** analysis , **real-time** analysis and **graph** processing
3. RDD  
Resilient distributed dataset (RDD), which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel. 

1. What operations RDD support?  
Action helps in bringing back the data from RDD to **the local machine**. An action’s execution is the result of all previously created transformations.  
Transformations are functions applied on RDD, resulting into another RDD. It does **not execute** until an action occurs.
2. Caching  
Spark also supports pulling data sets into a **cluster-wide in-memory cache**. This is very useful when data is accessed **repeatedly**, such as when querying a small “hot” dataset or when running an **iterative algorithm like PageRank**. As a simple example, let’s mark our linesWithSpark dataset to be cached:linesWithSpark.cache()
5. What does a Spark Engine do?  
Spark Engine is responsible for **scheduling, distributing and monitoring** the data application across the cluster.
6. Define Partitions?  
As the name suggests, partition is a smaller and logical **division of data**  similar to ‘split’ in MapReduce. Everything in Spark is a partitioned RDD.
8. What do you understand by **Transformations** in Spark?  
Transformations are functions applied on RDD, resulting into **another RDD**. It does **not execute until an action occurs**. 
9. Define Actions.  
An action helps in bringing **back the data from RDD to the local machine**. An action’s execution is the result of all **previously created transformations**. 
10. Define functions of SparkCore?  
Serving as the base engine, SparkCore performs various important functions like **memory management, monitoring jobs, fault-tolerance, job scheduling and interaction with storage systems**.
11. What is RDD Lineage?  
Spark does **not support data replication in the memory** and thus, if any data is lost, it is rebuild using RDD lineage. RDD lineage is a process that **reconstructs lost data partitions**. The best is that RDD always remembers how to build from other datasets.
12. What is Spark Driver?  
Spark Driver is **the program that runs on the master node of the machine** and declares transformations and actions on data RDDs. In simple terms, driver in Spark creates SparkContext, connected to a given Spark Master.
The driver also delivers the RDD graphs to Master, where the standalone cluster manager runs.
14. Name commonly-used Spark Ecosystems.  
    Spark SQL (Shark)- for developers.  
    Spark Streaming for processing live data streams.  
    GraphX for generating and computing graphs.  
    MLlib (Machine Learning Algorithms).  
    SparkR to promote R Programming in Spark engine.   
15. Define Spark Streaming.  
Spark supports stream processing – allowing stream processing of **live data streams**. The data from different sources like Flume, HDFS is streamed and finally processed to file systems, live dashboards and databases. It is similar to batch processing as the **input data is divided into streams** like batches.  
16. What is GraphX?  
Spark uses GraphX for **graph processing** to build and transform interactive graphs.    
17. What does MLlib do?  
MLlib is scalable **machine learning library** provided by Spark. It aims at making machine learning easy and scalable with common learning algorithms and use cases like clustering, regression filtering, dimensional reduction, and alike.  
18. What is Spark SQL?  
SQL Spark, better known as Shark is a novel module introduced in Spark to work with structured data and perform structured data processing. Through this module, Spark **executes relational SQL queries** on the data. The core of the component supports an altogether different RDD called SchemaRDD, composed of rows objects and schema objects defining data type of each column in the row. It is similar to a table in relational database.  


