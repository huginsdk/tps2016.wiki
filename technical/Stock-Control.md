
* **URL**

  /stock

* **Method:**

  `GET`

* **URL Params**
 
   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device password on ERP system which is provided to Hugin by customer  
   `barcode=[string]` Product Barcode Number 
   `serial=[string]` Product Serial Number 
   `pluno=[string]` Product id in ECRPOS db 
   


* **Success Response:**

  * **Code:** 200 <p>
  	**Content:** `ResultDetails : string (1500) `
 
 	Note: OrderInfo must contain a valid [GMPToken](Get-GMPToken) as a [CustomTag](Object-Definitions#customtag) field of ReferenceNumber type, otherwise it will be rejected by TPS system.
 	
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED  
    **Content:** `ResultDetails : string (1500) `<p>
    
  **Sample Call Uri**
  stock?okc_id={okc_id}&password={password}&barcode={barcode}&serial={serial}&pluno={pluno}

* **Sample WebService Code:**
				

	    [OperationContract]
	    [WebGet(UriTemplate = "stock?okcid={okc_id}&password={password}&barcode={barcode}&serial={serial}&pluno={pluno}",
	    ResponseFormat = WebMessageFormat.Json)]
	    string stock(string okc_id, string password, string barcode, string serial, string pluno)
	       {
	            //todo code here
	       }

