# project_ecommerce

This is jusk introductory project, where I have learned about databricks and introductory pyspark.


This project implements medallion architecture.

Made tables from raw data and then added new columns which contains source file data and also inserted time.

Bronze layer - gets data from data dump and have cleaned (changed data formats, removed duplicated and handled empty cells).

Silver layer - Make the data more clean

Gold layer - Joined few tables to make it Analyst friendly. 