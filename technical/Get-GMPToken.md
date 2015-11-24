# **You have to contact us for GMPToken webservice**

Returns fiscal token which is required to validate subsequent [Get Order](get-order) response.

* **URL**

  /token

* **Method:**

  `GET`
  

* **URL Params**

   **Required:**
 
   `erp_id=[string]` Unique ID for customer  
   `password=[string]` ERP system password provided to customer  
   `gib_licence_code=[string]` Revenue Authority Approval licence code  
   
*  **Data Params**

   None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ tokenId : 6z1ronjcsa2yyu569vm4}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "ERP user doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`
    
* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/token?erp_id=NB000001&password=fj1sw6q27r1omq&gib_licence_code=HUGINERP20150810",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```
  