## Airflow Connection

To use Alma APIs in Airflow, we need to set-up an Airflow [HTTP](https://airflow.apache.org/docs/apache-airflow/stable/concepts/connections.html) Connection. 

For example, setting a connection for Penn's Alma Sandbox, the following fields need to be set:
- **Conn Id**: penn_alma_connection
- **Conn Type**: HTTP
- **Host**: `https://api-na.hosted.exlibrisgroup.com/almaws/v1/bibs?`

## Airflow Variables
The Alma POST task requires Airflow Variables to be set (for Penn's Alma Sandbox):

- **import_profile_id**: (found in shared_configs)
- **alma_sandbox_api_key**: (found in shared_configs)
- **alma_prod_api_key**: (found in shared_configs)

