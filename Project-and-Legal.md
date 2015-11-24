# Project and legal

The most important rule of working with TPS is that your sales application must trigger fiscal operation at the time of initial interaction with the customer. 

Turkish Revenue Authority (GİB) requires that all receipt (fiş) transactions must **begin** and **end** at ECR manufacturer TSM (Trusted Service Manager). The service that performs this function inside Hugin's TSM is called TPS. 

All sales or pre-sales orders that may result in a fiscal receipt must start by acquiring a fiscal token from TPS first. In addition, other document types such as invoice and e-invoice (fatura, e-fatura, e-arşiv..) requiring credit card payment must also request a token from TPS.

###What does it mean for a transaction to begin at TSM?

For example, at table service restaurants TPS must be triggered at the time of ticket opening for each table (at the time new customer sits down at the table and places initial order) <p>

Likewise for self service or other type of cashier operated POS, [Get GMPToken](Get-GMPToken) must be called *before* first sales item is processed (i.e. first barcode is scanned or PLU button pressed and results are displayed on screen) 

This requires the cashier to know the type of fiscal document (receipt vs invoice) that will be printed and the payment method before transaction begins. Therefore the sales application would need to have an initial menu consisting of 3 buttons to initiate any sale transaction:

1. Receipt (Fiş)  
2. Invoice / Credit card (Fatura / kredi kartı)  
3. Invoice / Cash&other (Fatura / nakit, diğer)  

When either option 1 or 2 are selected, [Get GMPToken](Get-GMPToken) must be called immediately. Getting a token from this method, means TPS registers that a fiscal operation is now in progress in the sales application. Unless a valid "GMP token" is obtained first by sales application, the [Get Order](Get-Order) method cannot succeed at ECR-POS.

Clearly knowing payment and document types upfront may not be possible for all retail environments and furthermore may be too complex to manage at the POS. A simpler operational solution may be to obtain a token before any transaction, whether its mandatory or not. This is completely valid and legal too!

###Integration agreement

All software vendors willing to integrate with TPS have to sign a [binding agreement](https://docs.hugin.co/public.php?service=files&t=c9889cafebf12cd46c48cfcd67a7f868) with Hugin, accepting that their software will not violate above pricinciples and also will not function in any way to alter sales total or VAT calculations. Hugin will inform government authorities about the details of the software vendor, software model and version in order to obtain a license code for each software vendor.

In case the software is used for restaurant industry, a formal technical review by TUBITAK BILGEM and certification *may* be required.