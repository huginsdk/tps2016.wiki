This function is periodically called from ECR-POS in order to update product catalog information on the device (barcode, product name, price, etc...)

* **URL**

  /products

* **Method:**

  `GET`
  

* **URL Params**

   **Required:**
 
   `okc_id=[string]` Device Fiscal Serial Id  
   `password=[string]` Device password on ERP system which is provided toHugin by customer    
   
    **Optional:**
      
   `last_update_date=[DateTime]` Last update date of the product database on ECR-POS 
   
*  **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `result` note: [custom format](Object-Definitions#getproducts-result), not json
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `error : "No products found" `

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `error : "You are unauthorized to make this request." `
* **Sample WebService Code:**

		 [OperationContract]
		 [WebGet(UriTemplate = "products?okc_id={okc_id}&password={password}&last_update_date={last_update_date}")]
		 string products(string okc_id, string password, string last_update_date)
		 {
			 //todo code here
		 }  
* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/products?fiscal_id=FO00150111&password=fj1sw6q27r1omq",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
  

* **Sample result:** <p>

```

100000100000001234567890123BESLER ACIK SOSIS     00010000001KG  E0000101000000000135  
100000200000001234567890123MARLBORO UZUN SIGARA  00020000002KG  H0000202000000000  
100000300000001234567890123POLONEZ DANA ACIK SO  00030000003ADETD0000303000000000  
100000400000001234567890123MARET 5LI SOSIS       00040000004ADETM0000404000000000   
100000500000001234567890123MARET 10LU SOSIS      00050000005KUTUE0000505000000000012  
100000600000001234567890123BESLER VAK.SOSIS      00060000006KOLİH0000606000000000   

```

**Note:** In case of multiple PLU number occurrence in the product file, only first products details will be used.