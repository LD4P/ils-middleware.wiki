## Airflow Connection

To use Symphony's Web Services in Airflow, we need to set-up an Airflow [HTTP](https://airflow.apache.org/docs/apache-airflow/stable/concepts/connections.html) Connection. 

For example, setting a connection for Stanford Symphony's web services development server, the following fields need to be set:
- **Conn Id**: stanford_symphony_dev
- **Conn Type**: HTTP
- **Host**: `https://symws-dev.stanford.edu/symws/` (note the trailing slash)

**NOTE** the `login` and `password` fields are not used in the Connection but need to set as Airflow Variables that are used to create the body for the POST request.

## Airflow Variables
The Symphony login task requires to two Airflow Variables to be set (for the Symphony development server):

- stanford_symphony_dev_login
- stanford_symphony_dev_password