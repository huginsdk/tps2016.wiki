###SalesInfo  

Each sale (receipt, invoice..) is represented by SalesInfo object

| field name | description  |  type | optional |
| --- | --- | --- | --- |
| OkcId | ECR-POS Fiscal ID | String (10) |
| OkcPassword | ECR-POS authorization code for web service | String (10) | * |
| DocumentType | [DocumentType](Object-Definitions#documenttypes)| Int (1..7) |
| DocumentNo | Receipt number | Int (1.9999) |
| InvoiceNo | Invoice number | String | *1#
| InvoiceDate | Invoice date | Date | *1#
| Zno | Z number | Int (1..4000) |
| CreateDate | Document start date | DateTime |
| CashierNum | Cashier (Clerck) Id | Int (1..9) |
| SalesPerson | Sales person Id for document | Int  max (999.999) | *2# |
| CashInOutSerial | Cash In/Out rerefenceNumber | String max(32) | *3# |
| SaleItems[] | SaleItems | [ItemInfo](Object-Definitions#iteminfo) (0..128) |
| PayItems[] | PaymentItems | [PaymentInfo](Object-Definitions#paymentinfo) (0..10) |
| SalesTotal | SalesTotal for document | Int max (999.999) |
| DiscountCode | Content of discount code | String max(32) | *4# |
| DiscountInfo | Discount information for document | [DiscountInfo](Object-Definitions#discountinfo) | *5# |
| FooterNotes[] | Footer notes of document | String[] (0..10) max(25) | * |
| CustomerInfo | Customer informatıon | [CustomerInfo](Object-Definitions#customerinfo) | *6# |
| CustomTags[] | Custom tags | [CustomTag](Object-Definitions#customtag)(0..10) | * |
| OrderCode | OrderId | String (20) | * |
| UserName | OKM Username | String (20) | * |
| OperationCode | OKM Operationcode | String (20) | * |
| TokenId | Id for start GetOrder | String (10) | * |

1# DocumentType value is not 2

2# TPS will populate this field if the option to prompt for SalesPerson is activate on the ECR.

3# If Cash I/O function is performed on the ECR will print a information receipt. It value must be entered for start document. Entered value is sent to CashInOutSerial field.

4# This field is related to GetDiscount flow. Please [see](Function-Get-Discount) this method description for details.

5# This field is used when a subtotal discount is applied to sales document either by manual ECR operation or as part of an order sent to ECR.  

6# TPS will populate this field if the option to prompt for CustomerCode is active on the ECR.


###DocumentTypes

| field name | value  |  type |
| --- | --- | --- |
| Receipt | 1 | int |
| Invoice | 2 | int |
| EInvoice | 3 | int |
| EArchive | 4 | int |
| Food | 5 | int |
| Parking | 6 | int |
| Prepayment | 7 | int |

###ItemInfo
 Each line item in the sales document is represented by ItemInfo object  

| field name | description  |  type | optional |
| --- | --- | --- | --- |
| Quantity | Item's quantity| Decimal max (999.999,99) |
| Amount | The total amount of item | Decimal max (999.999,99) |
| PLUNo* | Product id in ECRPOS db | Int (0..100.000) |
| DepartmentId | Department (category) Id | Int (1..8) |
| VatRate | VAT rate | Int (0..99) | *
| Definition | The name of item | String max (20) |
| Barcode | Barcode number | String max (20) |
| ReferenceCode | Reference code of Item | String max (32) | *1# |
| SalesPerson | Sales person id of Item | Int  max (999.999) | *2# |
| ProductSerialNum| Serial number of product / Second Barcode Number | String max(32) | *3# |
| ItemNotes[] | Notes of item | string | * |
| DiscountInfo | Discount information of Item | [DiscountInfo](Object-Definitions#discountinfo) | *4# |
| Weighable | [Weighable Code](Object-Definitions#getproducts-result) | String max (1) | * |
| Price | Price of product | Decimal max (999.999,99) | * |
| OwnerCode | OwnerCode OKC | String  (00..99) | *5# |
| StockControl| StockControl for product | Int(0-1) | *6# |

Note: Department sales (if enabled on ECRPOS) are identified as PLUNo=0 

1# TPS will populate this field if the option to prompt for ReferenceCode is active on the ECR.   

2# TPS will populate this field if the option to prompt for SalesPerson is activate on theECR.

3# ECR has to product update property. If has format(products result) value or order content 'S' ECR ask second barcode before selling items and value must send ProductSerialNum field.

4# If apply product discount type, it must send discount [information](Object-Definitions#discountinfo) with this object.

5# It must install special application on ECR for use OwnerCode field.

6# ECR has to product update property. If has format(products result) value or order content '1' ECR ask stock before selling items.

###PaymentInfo

Each payment line item on the sales document is represented by PaymentInfo object

| field name | description  |  type | optional |
| --- | --- | --- | --- |
| Amount | The amount of payment | Decimal max (999.999,99) |
| PaymentType | Payment type | [PaymentTypes](Object-Definitions#paymenttypes) |
| InstallmentNo | Installment count of payment(eft-pos) | Int (1..99) | *1#
| CreditId | ECRPOS payment button number(0 for Check / Currency(foreign cash) transactions, 1-3 for buttons on device) | Int (1..3) | *1#
| Definition | Name of payment type | String max (30) |
| ReferenceCode | Id of Bank Operation | String max (30) | *1#
| IssuerId | Issuer Id of bank. Please [see]((Object-Definitions#bank_name_and_codes )). | String (16)| *1#
| CardNumber | Masked number of credit card | String (16) | *1#
| AcquirerId | Application(bank) short name | String (16) | *1#

1# if payment-type no credit

###Bank Name and Codes  

| Name | Code |
| --- | --- |
| Vakıfbank | VAK |
| HSBC | HSB |
| Kuveyttürk | KUV |
| Albaraka | ALB |
| TFKB | TFK |
| Denizbank | DNZ |
| TEB | TEB |
| Halkbank | HAL |
| İNGbank | ING |
| YapıKredi | YKB |
| Garanti | GRN |
| İşbank | ISB |
| Akbank | AKB |

###DiscountInfo

| field name | description  |  type | optional |
| --- | --- | --- | --- |
| DiscountTotal | Discount total value | Decimal max (999.999,99) | *1#
| DiscountRate | Discount rate value | Int (1..99) | *2#| 
| DiscountNotes[] | Discount notes | String | * |

*1# If discount rate greater than zero discount total must value zero.*

*2# If discount total greater than zero discount rate must value zero.*


###PaymentTypes

| field name | value  |  type |
| --- | --- | --- |
| Cash | 1 | Int |
| Check / Currency(foreign cash) | 2 | Int |
| Credit(credit card) | 3 | Int |

###CustomerInfo

| field name | description  |  type | optional |
| --- | --- | --- | --- |
| Name | Customer name | String max (30) | * |
| ID | Customer key(Customer phone Number) | String max (15) |

###CustomTag 
Used to add extra attributes to sales document

| field name | description  |  type |
| --- | --- | --- |
| Type | Custom value type | Int |
| Value | More information value | String max (30) |

Types of CustomTag info

| **Type** | **Description** |
| --- | --- |
| 4 | Vendor code |

###GetProducts result 
Length|Description
---|---
1    |Flag (1 if used, 0 if not used) – all active products should start with 1
6    |Plu number (leftpad with 0)
20    |Barcode(right pad with spaces)
20    |Product name (right pad with spaces)
9    |Unit price in cents (left pad with 0)
2    |Department code (01-08)
4    |Unit (complete with spaces on the right)
1    |“E”: weighted<br>“H”   Not weighted <br> “P”: Default price can be overriden by cashier <br> “S”:  Used for selling products with serial number tracking requirement
6    |Category ID(left pad with 0’s) note: future use purpose only
10    |Second unit price (left pad with 0’s) future use purpose only
1    |Stock Control Flag(0-1)
2    |Reference Code (Owner Code)
2    |Carrige return + line feed

**Sale Receipt Examples**

Sample 1

_There are one product + cash payment type in sample._

    {
    	"OkcId": "FO00000198",
    	"OkcPassword": "hgn2016",
    	"DocumentType": 1,
    	"SaleItems": [{
    		"Quantity": 1.0,
    		"Amount": 5.0,
    		"DepartmentId": 4.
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
    	"OrderCode": ""
    }


Sample 2

_There are three products + cash payment type + eft-pos payment type + product discount in sample._

    {
	"OkcId": "FO00000198",
	"OkcPassword": "hgn2016",
	"DocumentType": 1,
	"SaleItems": [{
		"Quantity": 1.0,
		"Amount": 5.0,
		"DepartmentId": 4,
		"Definition": "ÜRÜN 1001",
		"Barcode": "1897253786445",
		"Weighable": "",
		"Price": 5.0,
		"PLUNo": 1
	},
	{
		"Quantity": 2.0,
		"Amount": 20.0,
		"DepartmentId": 4,
		"Definition": "ÜRÜN 1002",
		"Barcode": "2897253786222",
		"Weighable": "",
		"Price": 10.0,
		"PLUNo": 2
	},
	{
		"Quantity": 1.0,
		"Amount": 12.0,
		"DepartmentId": 4,
		"Definition": "ÜRÜN 1003",
		"Barcode": "3897253786333",
		"Weighable": "",
		"Price": 12.0,
		"PLUNo": 3,
		"DiscountInfo": {
			"DiscountTotal": 3.0,
			"DiscountRate": 0,
			"DiscountNotes": []
		},
		
	}],
	"PayItems": [{
		"Amount": 9.0,
		"PaymentType": 1
	},
	{
		"Amount": 25.0,
		"PaymentType": 3
	}],
	"DiscountCode": "disc123",
	"SalesTotal": 34.0,
	"OrderCode": "4"
	}

Sample 3

_There are three products + cash payment type + eft-pos payment type + subtotal discount in sample._

    {
	"OkcId": "FO00000198",
	"OkcPassword": "hgn2016",
	"DocumentType": 1,
	"SaleItems": [{
		"Quantity": 1.0,
		"Amount": 5.0,
		"DepartmentId": 4,
		"Definition": "ÜRÜN 1001",
		"Barcode": "1897253786445",
		"Weighable": "",
		"Price": 5.0,
		"PLUNo": 1
	},
	{
		"Quantity": 2.0,
		"Amount": 20.0,
		"DepartmentId": 4,
		"Definition": "ÜRÜN 1002",
		"Barcode": "2897253786222",
		"Weighable": "",
		"Price": 10.0,
		"PLUNo": 2
	},
	{
		"Quantity": 1.0,
		"Amount": 12.0,
		"DepartmentId": 4,
		"Definition": "ÜRÜN 1003",
		"Barcode": "3897253786333",
		"Weighable": "",
		"Price": 12.0,
		"PLUNo": 3,
		
	}],
	"PayItems": [{
		"Amount": 9.0,
		"PaymentType": 1
	},
	{
		"Amount": 25.0,
		"PaymentType": 3
	}],
	"DiscountCode": "disc123",
	"DiscountInfo": {
		"DiscountTotal": 3.0,
		"DiscountRate": 0,
		"DiscountNotes": []
	},
	"SalesTotal": 34.0,
	"OrderCode": "4"
	}
