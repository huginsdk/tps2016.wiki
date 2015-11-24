# Purpose #
HuginTPS - GMP3RESTFul application to work with a sample web service, how it works and commissioning phase are covered by publication of this document.
# Design Details #

## discount##
Discount inquiry is made by ECR-POS before the sale is finalized. Function takes and returns "SalesInfo" object

**Sample Code: Discount function and parameters**

    [OperationContract]
	[WebInvoke(
	UriTemplate = "discount?okc_id={okc_id}&password={password}", 
	Method = "POST", 
	BodyStyle = WebMessageBodyStyle.Bare, 
	ResponseFormat = WebMessageFormat.Json, 
	RequestFormat = WebMessageFormat.Json)]
	string discount(string okc_id, string password, string sales_info)
	{
	   WSResult wsResult = null;
	   try 
	   {
	//TODO: sales info string in the deserializer to create objects by sales Info and apply discount.
	       string resultContent =JsonConvert.SerializeObject(salesInfo).Replace("\"", "'");
	       wsResult = new WSResult() { Code = 200, Content = resultContent };

    }
    catch (Exception ex)
    {
       wsResult = new WSResult() { Code = 400, Content = ex.Message };
    }

    return JsonConvert.SerializeObject(wsResult);        
	}
## Product Discount ##
Result should populate SalesInfo->ItemInfo->DiscountInfo object.
Note: ECR-POS will only take into consideration a limited set of fields in the response object. These fields are DiscountInfo, ItemInfo and FooterNotes.

**Sample Code: Product discount and send to ECR-POS**

    salesInfo.DiscountCode = "CXKU123Z";

	/* 
	* Discount promotional information sent by the info object.
	* If DiscountTotal sending DiscountRate have to 0.
	* If DiscountRate sending DiscountTotal have to 0.
	* If there isn't DiscountNotes send to empty.
	*/
	
	DiscountInfo discountInfo = new DiscountInfo();
	discountInfo.DiscountTotal = 1;
	discountInfo.DiscountRate = 0;
	discountInfo.DiscountNotes = new List<string>() { "3 AL 2 ODE" };
	                
	/*
	 * If the product is desired to apply the discount salesınfo-> saleıtems [x] object should be set of the area DiscountInfo.
	 *If the product is sent to discounts should be sent subtotal discount.
	 */
	salesInfo.SaleItems[0].DiscountInfo = discountInfo;

**Sample: Product discount, SalesInfo JSON content**

    {
	  "OkcId": "FA13000024",
	  "OkcPassword": "",
	  "TokenId": "",
	  "DocumentType": 1,
	  "SaleItems": [
	    {
	      "Quantity": 1.0,
	      "Amount": 9.9,
	      "ReferenceCode": "",
	      "DiscountInfo": {
	        "DiscountTotal": 1.0,
	        "DiscountRate": 0,
	        "DiscountNotes": [
	          "KOKULU SILGI"
	        ]
	      },
	      "PLUNo": 1
	    },
	    {
	      "Quantity": 1.0,
	      "Amount": 5.0,
	      "DiscountInfo": {
	        "DiscountTotal": 0.0,
	        "DiscountRate": 0,
	        "DiscountNotes": [
	          
	        ]
	      },
	      "PLUNo": 2
	    }
	  ],
	  "PayItems": [
	  ],
	  "SalesTotal": 14.9,
	  "FooterNotes": [
	    
	  ],
	  "DiscountCode": "3AL1ODE",
	  "DocumentNo": 1,
	  "ZNo": 4
	}

## Subtotal Discount ##
Result should populate SalesInfo->DiscountInfo object.

**Sample Code: Subtotal discount and send to ECR-POS**

    salesInfo.DiscountCode = "CXKU123Z";

	/* 
	* Discount promotional information sent by the info object.
	* If DiscountTotal sending DiscountRate have to 0.
	* If DiscountRate sending DiscountTotal have to 0.
	* If there isn't DiscountNotes send to empty.
	*/
	
	DiscountInfo discountInfo = new DiscountInfo();
	discountInfo.DiscountTotal = 1;
	discountInfo.DiscountRate = 0;
	discountInfo.DiscountNotes = new List<string>() { "3 AL 2 ODE" };
	                
	/*
	 * If the product is desired to apply the discount salesınfo-> saleıtems [x] object should be set of the area DiscountInfo.
	 *If the product is sent to discounts should be sent subtotal discount.
	 */
	salesInfo.SaleItems[0].DiscountInfo = discountInfo;

**Sample: Product discount, SalesInfo JSON content**
    
	{
	  "OkcId": "FA13000024",
	  "OkcPassword": "",
	  "TokenId": "",
	  "DocumentType": 1,
	  "SaleItems": [
	    {
	      "Quantity": 1.0,
	      "Amount": 9.9,
	      "ReferenceCode": "",
	      "PLUNo": 1
	    },
	    {
	      "Quantity": 1.0,
	      "Amount": 5.0,
	      "DiscountInfo": {
	        "DiscountTotal": 0.0,
	        "DiscountRate": 0,
	        "DiscountNotes": [
	          
	        ]
	      },
	      "PLUNo": 2
	    }
	  ],
	  "PayItems": [
	  ],
	  "SalesTotal": 14.9,
	  "FooterNotes": [
	    
	  ],
	  "DiscountCode": "3AL1ODE",
	  "DiscountInfo": {
	        "DiscountTotal": 1.0,
	        "DiscountRate": 0,
	        "DiscountNotes": [
	          "KOKULU SILGI"
	        ]
	      },
	  "DocumentNo": 1,
	  "ZNo": 4
	}

## order ##
Sales transaction (fiscal receipt) is prepared by ERP and requested by ECR-POS for printing and processing payment.

**Sample Code: Order content and send to ECR-POS**
   
	[OperationContract]
	[WebGet(UriTemplate = "order?okc_id={okc_id}&password={password}&order_id={order_id}")]
	string order(string okc_id, string password, string order_id)
	{
	    WSResult wsResult = null;
	    try
	    {
	        /* okc_id and password should be done with authority control. */
	
	        //Sample order content
	        string orderData = File.ReadAllText(TestDataFolder + "order.json");
	
	        //Order content includes salesinfo object.
	        SalesInfo salesInfo = JsonConvert.DeserializeObject<SalesInfo>(orderData);
	
	        string resultContent = JsonConvert.SerializeObject(salesInfo).Replace("\"", "'");
	        wsResult = new WSResult() { Code = ResponseCode.SUCCESS, Content = resultContent };
	
	    }
	    catch (Exception ex)
	    {
	        wsResult = new WSResult() { Code = ResponseCode.BADREQUEST, Content = ex.Message };
	    }
	    string result = JsonConvert.SerializeObject(wsResult);
	    return result;
	}
	
**Sample: Order JSON content**

    {
	  "OkcId": "FA13000024",
	  "OkcPassword": "",
	  "TokenId": "",
	  "DocumentType": 1,
	  "SaleItems": [
	    {
	      "Quantity": 1.0,
	      "Amount": 9.9,
	      "ReferenceCode": "",
	      "PLUNo": 1
	    },
	    {
	      "Quantity": 1.0,
	      "Amount": 5.0,
	      "PLUNo": 2
	    }
	  ],
	  "PayItems": [
	  ],
	  "SalesTotal": 14.9,
	  "FooterNotes": [
	    
	  ]
	}
## products ##
This function is periodically called from ECR-POS in order to update product catalog information on the device (barcode, product name, price, etc...)

**custom format:**
<table>
<thead>
<tr>
<th>Length</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>1</td>
<td>Flag (1 if used, 0 if not used) – all active products should start with 1</td>
</tr>
<tr>
<td>6</td>
<td>Plu number (leftpad with 0)</td>
</tr>
<tr>
<td>20</td>
<td>Barcode(right pad with spaces)</td>
</tr>
<tr>
<td>20</td>
<td>Product name (right pad with spaces)</td>
</tr>
<tr>
<td>9</td>
<td>Unit price in cents (left pad with 0)</td>
</tr>
<tr>
<td>2</td>
<td>Department code (01-08)</td>
</tr>
<tr>
<td>4</td>
<td>Unit (complete with spaces on the right)</td>
</tr>
<tr>
<td>1</td>
<td>“E”: weighted<br>“H”   Not weighted <br> “P”: Default price can be overriden by cashier <br> “S”:  Used for selling products with serial number tracking requirement</td>
</tr>
<tr>
<td>6</td>
<td>Category ID(left pad with 0’s) note: future use purpose only</td>
</tr>
<tr>
<td>6</td>
<td>Second unit price (left pad with 0’s) future use purpose only</td>
</tr>
<tr>
<td>2</td>
<td>Carrige return + line feed</td>
</tr>
</tbody>
</table>

**Sample: Custom format product list**

	{
	"Code":200,
	"Content":"
	1000001250001              EKMEK               00000007502AD  E0000000000000075
	1000002250002              KIBRIT              00000002502AD  H0000000000000025
	1000003250003              ÇAKMAK              00000010002AD  S0000000000000100
	1910004250004              SAKIZ               00000001004AD  H0000000000000010
	1910005250005              TOPİTOP             00000003504AD  H0000000000000035
	1910006250006              PET BARDAK          00000001005AD  H0000000000000010
	1910007250007              PET TABAK           00000001005AD  H0000000000000010
	1910008250008              YUMURTA ADET        00000002504AD  H0000000000000025
	1910009250009              LİMON ADET          00000002504AD  H0000000000000025
	1910010250010              KIVIRCIK            00000012504AD  H0000000000000125
	1910011250011              MARUL               00000013504AD  H0000000000000135
	1910012250012              MAYDANOZ            00000009504AD  H0000000000000095
	1910013250013              TERE                00000011504AD  H0000000000000115"
	}

**Sample Code: Product list send to ECR-POS**
    
	[OperationContract]
	[WebGet(UriTemplate = "products?okc_id={okc_id}&password={password}&last_update_date={last_update_date}")]
	string products(string okc_id, string password, string last_update_date)
	{
	    WSResult wsResult = null;
	    try
	    {
	        /* okc_id and password should be done with authority control. */
	
	        //Sample product list
	        string productData = File.ReadAllText(TestDataFolder + "products.txt");
	
	        wsResult = new WSResult() { Code = ResponseCode.SUCCESS, Content = productData };
	
	    }
	    catch (Exception ex)
	    {
	        wsResult = new WSResult() { Code = ResponseCode.BADREQUEST, Content = ex.Message };
	    }
	    string result = JsonConvert.SerializeObject(wsResult);
	    return result;
	}

## sale ##
Sales transaction (fiscal receipt) is completed on ECR-POS and sent to web service

**Sample Code: Get fiscal receipt content**
    
	[OperationContract]
	[WebInvoke(UriTemplate = "sale?okc_id={okc_id}&password={password}", 
	Method = "POST", 
	BodyStyle = WebMessageBodyStyle.Bare, 
	ResponseFormat = WebMessageFormat.Json, 
	RequestFormat = WebMessageFormat.Json)]
	string sale(string okc_id, string password, string sales_info)
	{
	    WSResult wsResult = null;
	    try
	    {
	        /* okc_id and password should be done with authority control. */
	
	        SalesInfo salesInfo = JsonConvert.DeserializeObject<SalesInfo>(sales_info);
	        string filePath = String.Format("{0}{1}_{2}_{3}.json", ECRDataFolder, okc_id, salesInfo.ZNo, salesInfo.DocumentNo);
	        File.WriteAllText(filePath, sales_info);
	
	        wsResult = new WSResult() { Code = ResponseCode.SUCCESS, Content = "Successfully" };
	    }
	    catch (Exception ex)
	    {
	        wsResult = new WSResult() { Code = ResponseCode.BADREQUEST, Content = ex.Message };
	    }
	    string result = JsonConvert.SerializeObject(wsResult);
	    return result;
	}


**Sample: Receipt JSON content**
    
	{
	"OkcId":"FO00000198",
	"OkcPassword":"",
	"TokenId":"",
	"DocumentType":1,
	"InvoiceNo":"",
	"InvoiceDate":"2015-10-01T16:05:45",
	"CreateDate":"2015-10-01T16:05:45",
	"CashierNum":"6",
	"SaleItems":[
	{
	"Quantity":1.0,
	"Amount":15.0,
	"DepartmentId":3,
	"VatRate":8.0,
	"Definition":"SULU BOYA",
	"Barcode":"123452",
	"ReferenceCode":"",
	"DiscountInfo":{
	"DiscountTotal":0.0,
	"DiscountRate":0,
	"DiscountNotes":[
	]
	},
	"Weighable":"",
	"Price":0.0,
	"SalesPerson":0,
	"ItemNotes":[
	],
	"PLUNo":1
	},
	{
	"Quantity":1.0,
	"Amount":0.25,
	"DepartmentId":2,
	"VatRate":1.0,
	"Definition":"KIBRIT ",
	"Barcode":"250002",
	"ReferenceCode":"",
	"DiscountInfo":{
	"DiscountTotal":0.0,
	"DiscountRate":0,
	"DiscountNotes":[
	]
	},
	"Weighable":"",
	"Price":0.0,
	"SalesPerson":0,
	"ItemNotes":[
	],
	"PLUNo":2
	}
	],
	"PayItems":[
	{
	"Amount":14.25,
	"PaymentType":1,
	"InstallmentNo":0,
	"CreditId":0,
	"Definition":"",
	"ReferenceCode":"",
	"IssuerId":"",
	"CardNumber":"",
	"AcquireId":""
	}
	],
	"SalesTotal":14.25,
	"FooterNotes":[
	],
	"CustomerInfo":{
	"Name":"",
	"ID":""
	},
	"CustomTags":[
	],
	"DiscountCode":"CXKU123Z",
	"DiscountInfo":{
	"DiscountTotal":1.0,
	"DiscountRate":0,
	"DiscountNotes":[
	]
	},
	"SalesPerson":0,
	"DocumentNo":8,
	"ZNo":2
	}

# Project Publish #
Web service is designed in RESTFul structure. The service is also defined functions;
<table>
  <tr>
    <th>
      Function
    </th>
    <th>
      Method
    </th>
    <th>
	Url
    </th>
    <th>
	POST Değeri
    </th>
  </tr>
  <tr>
    <td>
      discount
    </td>
    <td>
      POST
    </td>
    <td>
      TPSService/discount?okc_id={OKC_ID}&amp;password={PASSWORD}
    </td>
    <td>
      String Content : SalesInfo
    </td>
  </tr>
  <tr>
    <td>
      order
    </td>
    <td>
      GET
    </td>
    <td>
      TPSService/order?okc_id={OKC_ID}&amp;password={PASSWORD}&amp;order_id={ORDER_ID}
    </td>
    <td>
      -
    </td>
  </tr>
  <tr>
    <td>
      products
    </td>
    <td>
      GET
    </td>
    <td>
      TPSService/products?okc_id={OKC_ID}&amp;password={PASSWORD}&amp;last_update_date={LAST_UPDATE_DATE}
    </td>
    <td>
      -
    </td>
  </tr>
  <tr>
    <td>
      sale
    </td>
    <td>
      POST
    </td>
    <td>
      TPSService/sale?okc_id={OKC_ID}&amp;password={PASSWORD}
    </td>
    <td>
      String Content : SalesInfo
    </td>
  </tr>
</table>

   

 - There is TPSService_Publish.rar in shared web service folder. rar   
   file must be unrar and open to the outside via a broadcast server

 - The Web service runs in the folder where the "data" folder must be   
   present. If the “data” folder is not created in the folder created   
   when the required function is called.IIS_IUSRS users should be given 
   full authority.

 - "data" folder of the sales receipt is sent from theECR-POS's sales   
   and promotion details will be saved from being questioned.  
   
 - "sale" service by calling and “FiscalId_ZNo_FişNo.json”      
   (FO00000198_2_3.json) format file created.    

 - Discount questioned and  “FiscalId_ZNo_FişNo_promo.json”
   (FO00000198_2_3_promo.json) format file created.
   
 - “testdata” folder is contains sample data files. If service call   
   “order” function, service send to ECR-POS “order.json” file content. 
   If service call “products” function , service send to ECR-POS   
   “products.txt” file content.
   
 - Web services functions have been designed to take data from a file.

# Project Coding #

 - TPSService.rar file unrar to a folder.
 - “HuginTPSSampleWS.sln” file is double-clicked and opened project.
 - Project is builded.

![enter image description here](http://hugin.com.tr/hugintps/images/1build.png)

 - If build is successful, project runs.
 
![enter image description here](http://hugin.com.tr/hugintps/images/2run.png)

 - Index.html page opens when the project started.

![enter image description here](http://hugin.com.tr/hugintps/images/3index.png)

 - Clicking on the links page of the web service revenues.

![enter image description here](http://hugin.com.tr/hugintps/images/4service.png)

 - Service functions help can be seen from the link.

![enter image description here](http://hugin.com.tr/hugintps/images/5help.png)

 - Codes for service "restfulservice.cs" It's in the file. Service functions will be made regarding the development or update this file when you are done.
 - The following steps will be followed when the Web service publisher and output all the files on the server will be launched.

![enter image description here](http://hugin.com.tr/hugintps/images/6publish.png)

![enter image description here](http://hugin.com.tr/hugintps/images/7folder.png)
 
Happy Coding.