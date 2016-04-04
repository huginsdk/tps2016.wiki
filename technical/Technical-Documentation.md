###1. Introduction

This document defines the RESTful web services that make up Hugin TPS.
 
TPS framework consists of two seperate web services:

1) OKC-WS: Partner owned web service  
2) GMP-WS: Hugin owned Web Service

###2. OKC-WS
OKC-WS consists of several functions hosted on client servers. Partner should provide below parameters to Hugin, which registers them in the TPS gateway system:

- url (i.e. https://myshoperp.com/hugintps/) ****url must be https****
- password

####2.1 [Register Sale](Function-Register-Sale)
Used for receiving completed sales transaction from ECR-POS

####2.2 [Get Discount](Function-Get-Discount)
Used for applying discount information to receipt before sale is completed.

####2.3 [Get Products](Function-Get-Products)
Sends product barcode, price and similar info to ECR-POS 

####2.4 [Get Order](Function-Get-Order)
Sends sales transaction to ECR-POS

####2.5 [Put Order](Function-Put-Order)
Used for getting order error conditions from ECR-POS

####2.6 [Stock Control](Function-Stock-or-Serial-Control)
Used for getting stock and series from ECR-POS

###3. GMP-WS

####3.1 [GetToken](Get-GMPToken)
Used for receiving fiscal token from Hugin TSM