Sales transaction (fiscal receipt) is completed on ECR-POS  and sent to web service

* **URL**

  /sale

* **Method:**

  `POST`
  

* **URL Params**

**Required:**

   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device Password  
   
*  **Data Params**

    **Required:**
 

   `salesinfo:[SalesInfo]`[Sales Document](Object-Definitions#salesinfo)
   ***salesinfo object is send with HeaderRequest.***

* **Success Response:**

  * **Code:** 200 <p>
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST  
    **Content:** `ResultDetails : string (1500)`

  OR

  * **Code:** 401 UNAUTHORIZED  
    **Content:** ` ResultDetails : string (1500)`<p>

* **Sample WebService Code:**

		   [OperationContract]
	       [WebInvoke(UriTemplate="sale?okc_id={okc_id}&password={password}",
	            Method = "POST",
	            ResponseFormat = WebMessageFormat.Json)]
	        string sale(string okc_id, string password)
	        {
				string salesinfo = HttpContext.Current.Request.Headers["salesinfo"].ToString();
				
			    //todo code here
		    }
    

