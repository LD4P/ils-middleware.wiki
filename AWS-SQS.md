DAGs in the `ils-middleware` Airflow responds to messages posted to AWS [SQS service](https://aws.amazon.com/sqs/) using the [SQSSensor](https://airflow.apache.org/docs/apache-airflow/1.10.12/_api/airflow/contrib/sensors/aws_sqs_sensor/index.html). 

## Current SQS Queues and adding as Airflow Variables
We are storing the root URL for each of the queues as Airflow Variables so that they are available to the calling institutional
DAGs.

### Sinopia Development Environment:
- Name: **cornell-ils** URL: https://sqs.us-west-2.amazonaws.com/418214828013/cornell-ils
- Name: **stanford-ils** URL: https://sqs.us-west-2.amazonaws.com/418214828013/stanford-ils
- Airflow Variable:
  - **key**: `sqs_dev`
  - **value**: https://sqs.us-west-2.amazonaws.com/418214828013/

### Sinopia Stage Environment:
- Name: **cornell-ils**   URL: https://sqs.us-west-2.amazonaws.com/742528315309/cornell-ils
- Name: **stanford-ils** URL: https://sqs.us-west-2.amazonaws.com/742528315309/stanford-ils
- Airflow Variable:
  - **key**: `sqs_stage`
  - **value**: https://sqs.us-west-2.amazonaws.com/742528315309/s


## Setting up AWS Airflow Connection
The credentials for connecting to the AWS SQS queue are set as an Airflow [Connectino](https://airflow.apache.org/docs/apache-airflow/stable/concepts/connections.html). This can be manually set through the UI but we should investigate retrieving theses credentials from our Vault instance. More information on the specific values that can be set are at [Amazon Web Services Connection](https://airflow.apache.org/docs/apache-airflow/1.10.12/howto/connection/aws.html). 

Through the UI, the **Conn Type** should be set to *Amazon Web Services*, the **Login** should be set to *AWS access key ID*, 
the **Password** to the *AWS secret access key*. 

![Screenshot of Add Connection in Airflow](aws-connection.png)

In the **Extra** field, we add a JSON string with the following fields:
- **role_arn**: "Value for the Role"
- **region_name**: "us-west-2", this shouldn't change

```json
{
  "role_arn": "{needs value of ECS ARN}",
  "region_name": "us-west-2" 

}
```

![Screen shot of Extra field in Add Connection in Airflow](aws-connection-extra.png)
   
