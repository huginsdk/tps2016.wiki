****This feature is not currently active ****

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

* **Success Response:**

  * **HttpCode:** 200 <br />
    **HttpContent:** `6z1ronjcsa2yyu569vm4` - tokenid value
 
* **Error Response:**

  * **HttpCode:** 404 NOT FOUND
    **HttpContent:** `"ERP user doesn't exist"`

  OR

  * **HttpCode:** 401 UNAUTHORIZED
    **HttpContent:** `"You are unauthorized to make this request."`
    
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
  