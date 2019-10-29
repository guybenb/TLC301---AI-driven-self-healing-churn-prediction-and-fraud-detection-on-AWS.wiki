### build,train and deploy a churn prediction model using Amazon SageMaker

* login to AWS Console 
* in the search bar enter 'sagemaker' and select 'Amazon SageMaker'
* click on on 'notebook instances' and create a notebook instance
* go ahead a create a sagemaker notebook instance select ml.t2.medium as your notebook instance type .
* open the sagemaker notebook instance you have created 
* go to 'SageMaker Examples'
* click on 'Introduction to Applying Machine Learning'
* click on use next to 'xgboost_customer_churn.ipynb'
* go through the sagemaker notebook
* point to your S3 bucket 

![image](https://user-images.githubusercontent.com/39404214/67757313-7a154080-fa33-11e9-92be-3e714c42db9c.png)

*inspect your sample dataset :

![image](https://user-images.githubusercontent.com/39404214/67757613-0fb0d000-fa34-11e9-9939-2f6e67c9d94b.png)

*go through the notebook examine the data and walk through the instructions .

*train your model 

*deploy an endpoint



### integrate your Churn Prediction endpoint with Amazon connect

we would like to create an amazon connect instance which will have 2 agent queues:

1. basic queue
1. expert queue

the logic is that whenever there is an incoming call in real time there is a lambda function which triggers the churn prediction endpoint based on the customer data and according to the result (churn/not churn) the call will be routed 
between the queues .


![image](https://user-images.githubusercontent.com/39404214/67765067-2ad70c00-fa43-11e9-8918-477b83cd93c7.png)


lambda function code:




