Discount inquiry is made by ECR-POS before the sale is finalized. Function takes and resturns ''SalesInfo" object' 

* **URL**

  /discount

* **Method:**

  `POST`

* **URL Params**

   **Required:**
 
   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device password on ERP system which is provided toHugin by customer  
   
      
*  **POST Data**

   **Required:**

    `[SalesInfo]` [Sales Document](Object-Definitions#salesinfo)
     ***salesinfo object as json content is send with Request Payload - RAW Body.***

* **Success Response:**

  * **HttpCode:** 200 <p>
  	**HttpContent:**` `[`SalesInfo`](Object-Definitions#salesinfo)` ` (json content)<p>

 **Content " must not contain. ( " replace ' )** 
 
* **Error Response:**

  * **HttpCode:** 404 NOT FOUND 
    **HttpContent:** ` result - string`<p>

  OR

  * **HttpCode:** 401 UNAUTHORIZED  
    **HttpContent:** ` result - string`<p>
    
* **Sample WebService Code:**

		[OperationContract]
        [WebInvoke(UriTemplate = "discount?okc_id={okc_id}&password={password}",
            Method = "POST",
            RequestFormat = WebMessageFormat.Json,
           ResponseFormat = WebMessageFormat.Json)]
        string discount(string okc_id, string password, Stream strPost)
        {
			string salesinfo = new StreamReader(strPost).ReadToEnd();
	            
	            \\OR
	            
				string salesinfo = System.Text.Encoding.UTF8.GetString(OperationContext.Current.RequestContext.RequestMessage.GetBody<byte[]>());
				
			    //todo code here
		}



* **Result:**

	There can be two types of results to this query

	###Subtotal discount 
 
	Result should populate [SalesInfo](Object-Definitions#salesinfo)->[DiscountInfo](Object-Definitions#discountinfo) object.
	
	###Product discount
 
	Result should populate [SalesInfo->ItemInfo](Object-Definitions#iteminfo)->[DiscountInfo](Object-Definitions#discountinfo) object.
 
	Note: ECR-POS will only take into consideration a limited set of fields in the response object. These fields are DiscountInfo, ItemInfo and FooterNotes.