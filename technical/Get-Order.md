Sales transaction (fiscal receipt) is prepared by ERP and requested by ECR-POS for printing and processing payment.

* **URL**

  /order

* **Method:**

  `GET`

* **URL Params**

   **Required:**
 
   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device password on ERP system which is provided to Hugin by customer  
   
   **Optional:**
   
   `order_id=[string]` 
      
*  **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <p>
  	**Content:** ` `[`SalesInfo`](Object-Definitions#salesinfo) (json content)<p>
 
 	Note: OrderInfo must contain a valid [GMPToken](Get-GMPToken) as a [CustomTag](Object-Definitions#customtag) field of ReferenceNumber type, otherwise it will be rejected by TPS system.
 	
* **Error Response:**

  * **Code:** 404 ORDER NOT FOUND  

  OR

  * **Code:** 401 UNAUTHORIZED  
    **Content:** `ResultDetails : string (1500) `<p>
    
  