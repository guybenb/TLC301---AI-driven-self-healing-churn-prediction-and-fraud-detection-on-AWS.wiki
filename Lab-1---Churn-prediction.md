### build,train and deploy a churn prediction model using Amazon SageMaker

* login to AWS Console 
* in the search bar enter 'sagemaker' and select 'Amazon SageMaker'
* click on on 'notebook instances' and create a notebook instance
* enter a name for your notebook instance
* select ml.m5.xlarge as your notebook instance type 
* under 'IAM role' create a new role 
* select 'Any S3 bucket' and click create new role
![image](https://user-images.githubusercontent.com/39404214/68408100-aab85100-017c-11ea-927a-9b29a37dc495.png)

* go ahead and click on 'Create notebook instance'

![image](https://user-images.githubusercontent.com/39404214/68397601-5eb0e080-016b-11ea-864d-df6f376cfec7.png)
* under 'notebook instance' once your instance status will show 'InService' , click on 'OpenJupyter' under Actions
![image](https://user-images.githubusercontent.com/39404214/68397725-8bfd8e80-016b-11ea-88af-1f6a8e391bd1.png)
* click on the 'SageMaker Examples' tab
* click on 'Introduction to Applying Machine Learning'
* click on the'use' button next to 'xgboost_customer_churn.ipynb'
![image](https://user-images.githubusercontent.com/39404214/68398082-17771f80-016c-11ea-95dc-186cbe95e8bd.png)
* select 
* go through the sagemaker notebook
* point to your S3 bucket where the sample dataset will be downloaded to .

![image](https://user-images.githubusercontent.com/39404214/68398323-7472d580-016c-11ea-8f08-2d0777698fc9.png)

*you can now click on the 'Cell' tab and then select 'Run All' :

![image](https://user-images.githubusercontent.com/39404214/68398566-dfbca780-016c-11ea-997b-618a304a4a3d.png)



*go through the notebook examine the the different steps:

1. data exploration
1. model training
1. endpoint deployment 





### create a lambda which will invoke the sagemaker endpoint

* go to the lambda console
* create a new lambda function
* select 'author from scratch'
* give a name for your lambda function
* select python 3.7 runtime
* make sure your lambda function has permission to invoke sagemaker endpoint 
* copy the following lambda function to the console:


```python
import os
import io
import boto3
import json
import csv
# grab environment variables
#ENDPOINT_NAME = os.environ['ENDPOINT_NAME']
runtime= boto3.client('runtime.sagemaker')
def lambda_handler(event, context):
    print("Received event: " + json.dumps(event, indent=2))
    data = json.loads(json.dumps(event))
    payload ="0,47,28,141.3,94,168.0,108,113.5,84,7.8,2,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,0,0,1,0,0"
    print(payload)
    response = runtime.invoke_endpoint(EndpointName='xgboost-2019-03-22-11-38-32-449',
                                       ContentType='text/csv',
                                       Body=payload)
```
* save 

the payload will contain the customer sample in a CSV format which we will 'inject' into the endpoint .

as you can see below we have hard-coded in this example the customer data which should invoke the endpoint returning 'Churn'

lambda function code:




### integrate your Churn Prediction endpoint with Amazon connect

we would like to create an amazon connect instance which will have 2 agent queues:

1. basic queue
1. expert queue

the logic is that whenever there is an incoming call in real time there is a lambda function which triggers the churn prediction endpoint based on the customer data and according to the result (churn/not churn) the call will be routed 
between the queues .


![image](https://user-images.githubusercontent.com/39404214/67765067-2ad70c00-fa43-11e9-8918-477b83cd93c7.png)



