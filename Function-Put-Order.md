The Order details that were received by [Get Order](get-order), are validated by ECR POS, any errors found are reported to ERP by this method.

* **URL**

  /order

* **Method:**

  `PUT`
  

* **URL Params**

   **Required:**
 
   `order_id=[string]` Order that had an error at ECR-POS  
   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device Password  
   `error_code=[string]` [(ErrorCode list)](put-order#error-codes-reference)
   `error_desc=[string]` [(ErrorDesc List)](put-order#error-codes-reference)
   
* **Success Response:**

  * **HttpCode:** 200 <br />
 
* **Error Response:**

  * **HttpCode:** 401 UNAUTHORIZED 
    **HttpContent:** `result - string ` 

  OR
    
  * **HttpCode:** 404 ORDER NOT FOUND  
    **HttpContent:** `result - string ` 

###Error codes reference

Error Code | Error description
---|---
1 |    "Undefined error"  
2 |    "Total mismatch"
3 |    "Too many sales items"
4 |    "Undefined department"
5 |    "Total:quantity mismatch"
6 |    "Total amount too high"
7 |    "Sales total doesnt match payment total"
8 |    "Receipt limit exceeded"
9 |    "Daily limit exceeded"
10 | "Credit payment function undefined
11 | "Too many payment items"
12 | "System error"
13 | "Undefined PLU"
14 | "Empty content"
15 | "Not authorised for requesting token"