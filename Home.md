Welcome to the Data Warehouse wiki!

As a data engineer, I want to implement a data warehouse on AWS including scalable storage, ETL strategies and design and query optimization.

![](https://github.com/Jeremy-Tian/Data-Lake/blob/master/DWH%20Arch.png)

A DWH is a system that retrieves and consolidates data periodically from data source systems into a dimensional / normalized data store. It is used for BI or analytical activities.   

The dimensional model is designed to make it easy for users to work with the data and improve the analytical query performance. 

![](https://github.com/Jeremy-Tian/Data-Lake/blob/master/Solution%20Arch.png)

A Data Mart is an index and extraction system. It is an important subset of a data warehouse. It is subject-oriented, and it is designed to meet the needs of a specific group of users. Data marts are fast and easy to use, as they make use of small amounts of data.

![SQL ETL](https://github.com/Jeremy-Tian/Data-Lake/blob/master/SQL%20ETL.png)
SQL to SQL ETL. To copy the results of a query to another table in the same database

![ETL AWS](https://github.com/Jeremy-Tian/Data-Lake/blob/master/ETL%20AWS.png)

Amazon Elastic Compute Cloud has the scheduling capabilities to copy and transfer the data btw database and s3. It issues command pointing RDS to a s3 bucket and transfering the data. Then it sends a command to Redshift. The Redshift can point to S3 bucket and get the data from S3.

Amazon S3 provides object storage through a web service interface. 
Amazon Redshift is massively parallel Processing(MPP) database parallelize the execution of one query on multiple CPUs/machines. 

Amazon Redshift is massively parallel processing database parallelize the execution of one query on multiple CPUs / machines. 