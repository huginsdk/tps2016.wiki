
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
  		
* **Error Response:**

**If no sale send stock message on ResultDetails field. This message shown on ecr screen**

  * **Code:** 401 UNAUTHORIZED  
    **Content:** `ResultDetails : string (40) `<p>
    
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
