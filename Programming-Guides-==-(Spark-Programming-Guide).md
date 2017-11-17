## Overview

At a high level, every Spark application consists of a **_driver program_** that
  * runs the user's **main** function and 
  * executes various **parallel** operations on a cluster

Two abstractions:

1. a **_resilient distributed dataset_** (RDD), which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel.

1.1. RDDs are created by starting with a file in the Hadoop file system (or any other Hadoop-supported file system), or an existing Scala collection in the driver program, and transforming it. 
&nbsp;&nbsp;  1.2. Users may also ask Spark to persist an RDD in memory, allowing it to be reused efficiently across parallel operations.
&nbsp;&nbsp;  1.3. Finally, RDDs automatically recover from node failures.

2. **_shared variables_** that can be used in parallel operations. 


## Linking with Spark

## Initializing Spark

## Resilient Distributed Datasets (RDDs)

## Shared Variables

## Deploying to a Cluster

## Launching Spark jobs from Java / Scala

## Unit Testing
