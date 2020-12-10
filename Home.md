## Börsdata database
```import ccm_db_api as api_utils```    
```borsdata = api_utils.Borsdata(key = '*****************')```

The `Borsdata` class contains functions for retrieving data from Börsdata's database. This requires an api key.

## Guldgruvan
```import ccm_db_api as api_utils```  
```guldgruvan = api_utils.Guldgruvan(key = '*****************')```

The `Guldgruvan` class contains functions for retrieving data from CCM's database. This requires an api key.  

### Guldgruvan API Overview
* A Python function in this package makes a request to an HTTP endpoint.
* An endpoint in API Gateway calls a Lambda function.
* The Lambda function executes an SQL query to the Guldgruvan database.
* API Gateway returns the output of the Lambda function.
* The Python function translates the JSON output to a Pandas dataframe.

### Common errors
* Numpy fails to pass a sanity check: downgrade numpy with ```pip install numpy==1.19.3```  
