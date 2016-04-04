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
   
   `order_id=[string]` It is entered on ECR-POS
      
* **Success Response:**

  * **HttpCode:** 200 <p>
  	**HttpContent:** ` `[`SalesInfo`](Object-Definitions#salesinfo) (json content)<p>
 
 	Note: OrderInfo must contain a valid [GMPToken](Get-GMPToken) ([SalesInfo->TokenId](Object-Definitions#salesinfo)) otherwise it will be rejected by TPS system.  **This feature is not currently active **
 	
* **Error Response:**

  * **HttpCode:** 404 ORDER NOT FOUND  
    **HttpContent:** ` result - string`

  OR

  * **HttpCode:** 401 UNAUTHORIZED  
    **HttpContent:** ` result - string`
 

_You should send this content for try order web service function_

    {
        "OkcId": "FO00000198",
        "OkcPassword": "hgn2016",
        "DocumentType": 1,
        "SaleItems": [{
            "Quantity": 1.0,
            "Amount": 5.0,
            "DepartmentId": 4,
            "Definition": "URUN 1000",
            "Barcode": "897253786445",
            "Weighable": "H",
            "Price": 5.0,
            "PLUNo": 1
        }],
        "PayItems": [{
            "Amount": 5.0,
            "PaymentType": 1
        }],
        "SalesTotal": 5.0,
        "OrderCode": "ABC123"
    }