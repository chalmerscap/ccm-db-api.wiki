1. Enter the Lambda service in the AWS Console and click **Create function**.
	* **Function name**: Should refer to the query this endpoint is associated to.
	* **Runtime**: Python 3.8
	* **Execution role**: Use an existing role  -> *RoleForLambda*
	* **VPC**: Choose the one that the database is located in.
	* **Subnets**: Choose 2+
	* **Security groups**: Choose the one that allows incoming access to the database. Probably *launch-wizard-2*.

2. In the **Function code** window / **Actions** / **Upload a file from Amazon S3**, enter the S3 link to the resource with the necessary Python packages for the lambda function: `s3://ccmlambdabucket/pymysql_archive.zip` and save.

3. Create a file *lambda_function.py* in the Lambda function's top directory. Copy the contents from the file *helper_files\lambda_function.py* in this repo to the *lambda_function.py* file in the **Function code** window.

4. Set the **Environment variables**:
	* ```DATABASE``` := ```guldgruvan```
	* ```DBUSER``` := ```ccm_user```
	* ```ENDPOINT```:= ```guldgruvan.cociqzmze0qh.eu-west-3.rds.amazonaws.com```
	* ```PASSWORD``` := ```***************``` (Password to the RDS database)
	* ```PORT``` := ```3306```  

	Note: A better way of storing the database credentials is with Secrets Manager, so this is subject to change.

5. Implement the database query in *lambda_function.py*.

6. Enter the API Gateway service in the AWS Console and open the **Guldgruvan** API. Select the resource to place the new resource under (place the new endpoint in the right version) and click **Actions** / **Create resource**. Choose name and **Create resource**.
7. **Actions** / **Create method** and choose the type of method. (GET if retrieving data)
	* **Integration type**: Lambda function
	* **Lambda Function**: Enter the name of the Lambda function
8. Configure the **Method Request**:

	* **Settings** / **API Key  Required**: True
	* **URL Query String Parameters**: Add parameters for the parameters you want passed to the lambda function. 
9. Add a mapping template to the **Integration request** if there are parameters to be passed to the lambda function:
	* **Mapping templates** / **Request body passthrough**: *When there are no...*
	* Add this mapping template:
		* **Content-Type**: application/json
		* Copy the code from the *helper_files\mapping-template.txt* file in this repo to the input window and save.
