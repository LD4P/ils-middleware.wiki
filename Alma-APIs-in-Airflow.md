## Airflow Connection

To use Alma APIs in Airflow, we need to set-up an Airflow [HTTP](https://airflow.apache.org/docs/apache-airflow/stable/concepts/connections.html) Connection. 

For example, setting a connection for Penn's Alma Sandbox, the following fields need to be set:
- **Conn Id**: penn_alma_connection
- **Conn Type**: HTTP
- **Host**: `{uri_region}/almaws/v1/bibs?`

## Airflow Variables
The Alma POST task requires Airflow Variables to be set (for Penn's Alma Sandbox):

- **import_profile_id (optional)**: (found in shared_configs)
- **alma_sandbox_api_key**: (found in shared_configs)
- **alma_prod_api_key**: (found in shared_configs)
- **alma_uri_region**: (see below)

### Set one of the following for an Alma DAG variable of  

- North America	Region
value: `https://api-na.hosted.exlibrisgroup.com`
- Europe Region
value: `https://api-eu.hosted.exlibrisgroup.com`
- Asia Pacific Region
value: `https://api-ap.hosted.exlibrisgroup.com`
- Canada Region	
value: `https://api-ca.hosted.exlibrisgroup.com`
- China	Region
value: `https://api-cn.hosted.exlibrisgroup.com.cn`
