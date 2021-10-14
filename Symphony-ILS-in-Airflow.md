To use Symphony's Web Services in Airflow, we need to set-up an Airflow [HTTP](https://airflow.apache.org/docs/apache-airflow/stable/concepts/connections.html) Connection. **NOTE** the `login` and `password` fields are not used in the Connection but need to set as Airflow Variables that are used to create the body for the POST request.

The Symphony login task requires to two Airflow Variables to be set (for the Symphony development server):

- stanford_symphony_dev_login
- stanford_symphony_dev_password