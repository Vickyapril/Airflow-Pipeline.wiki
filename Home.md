Welcome to the Airflow-Pipeline wiki!

Built a  data pipeline of a Real-Time case study using Airflow.

We use docker container to build Airflow environment and pull the dependencies Mysql,postgres and Puckel's Airflow image.

Here we just created a data pipeline with the following tasks to be run on the airflow 
1. Check for the source file 
2. Clean the data and save into Mysql
3. Some aggregations for Analysis parallely 
4. Export into csv 
5. Send an email notification

