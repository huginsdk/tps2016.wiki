Sales transaction (fiscal receipt) is completed on ECR-POS  and sent to web service

* **URL**

  /sale

* **Method:**

  `POST`
  

* **URL Params**

	**Required:**
	
	   `okc_id=[string]` Device Fiscal Serial Id  
	   `password=[string]` Device Password  
   
*  **POST Data**

    **Required:**
 

   `[SalesInfo]`[Sales Document](Object-Definitions#salesinfo)
   ***salesinfo object as json content is send with Request Payload - RAW Body.***

* **Success Response:**

  * **HttpCode:** 200 <p>
 
* **Error Response:**

  * **HttpCode:** 400 BAD REQUEST  
    **HttpContent:** ` result - string`

  OR

  * **HttpCode:** 401 UNAUTHORIZED  
    **HttpContent:** ` result - string`<p>

* **Sample WebService Code:**

		   [OperationContract]
	       [WebInvoke(UriTemplate="sale?okc_id={okc_id}&password={password}", Method = "POST",
	        RequestFormat = WebMessageFormat.Json,
           ResponseFormat = WebMessageFormat.Json)]
	        string sale(string okc_id, string password, Stream strPost)
	        {
	            string salesinfo = new StreamReader(strPost).ReadToEnd();
	            
	            \\OR
	            
				string salesinfo = System.Text.Encoding.UTF8.GetString(OperationContext.Current.RequestContext.RequestMessage.GetBody<byte[]>());
				
			    //todo code here
		    }