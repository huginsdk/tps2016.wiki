Discount inquiry is made by ECR-POS before the sale is finalized. Function takes and resturns ''SalesInfo" object' 

* **URL**

  /discount

* **Method:**

  `POST`

* **URL Params**

   **Required:**
 
   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device password on ERP system which is provided toHugin by customer  
   
      
*  **Data Params**

   **Required:**

    `sales_info=[SalesInfo]` [Sales Document](Object-Definitions#salesinfo)
     ***salesinfo object is send with HeaderRequest.***

* **Success Response:**

  * **Code:** 200 <p>
  	**Content:** ` `[`SalesInfo`](Object-Definitions#salesinfo)` `<p>

 **Content " must not contain.  " replace '** 
 
* **Error Response:**

  * **Code:** 404 DISCOUNT NOT FOUND 

  OR

  * **Code:** 401 UNAUTHORIZED  
    **Content:** `ResultDetails : string (1500)`<p>
    
* **Sample WebService Code:**

		 [OperationContract]
        [WebInvoke(UriTemplate = "discount?okc_id={okc_id}&password={password}",
            Method = "POST",
            ResponseFormat = WebMessageFormat.Json)]
        string discount(string okc_id, string password)
        {
			string salesinfo = HttpContext.Current.Request.Headers["salesinfo"].ToString();
		
	        //todo code here
		}



* **Result:**

	There can be two types of results to this query

	###Subtotal discount 
 
	Result should populate [SalesInfo](Object-Definitions#salesinfo)->DiscountInfo object.
	
	###Product discount
 
	Result should populate [SalesInfo->ItemInfo](Object-Definitions#iteminfo)->DiscountInfo object.
 
	Note: ECR-POS will only take into consideration a limited set of fields in the response object. These fields are DiscountInfo, ItemInfo and FooterNotes.