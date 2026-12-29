



# Stripe
  
Module to send logs to Rocketbot Orchestrator and alerts to emails configured in process.  

*Read this in other languages: [English](Manual_Stripe.md), [Português](Manual_Stripe.pr.md), [Español](Manual_Stripe.es.md)*
  
![banner](imgs/Banner_Stripe.png)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  


## Description of the commands

### Login
  
Input the fresh token client id and client secret to get the access token
|Parameters|Description|example|
| --- | --- | --- |
|client ID of the new token||ID|
|Optional wait time (seconds)|Maximum wait time for a response from Stripe, in seconds. Default 60 seconds.|60|

### Create Invoice
  
Create an invoice for the customer
|Parameters|Description|example|
| --- | --- | --- |
|Days Till Due|Days the customer has to pay the invoice|1-1-2030|

### Send Invoice
  
Send invoice to the customer
|Parameters|Description|example|
| --- | --- | --- |

### Add Item
  
Add an item to the invoice
|Parameters|Description|example|
| --- | --- | --- |
|Item Name|Name of the item that will be added to the invoice|item 1|
|Price|Price of the item that will be added to the invoice|200|
|Quantity|Quantity of the item that will be added to the invoice|5|
|Currency|Currency of the invoice|currency|

### Add Customer
  
Add a recipient to the invoice
|Parameters|Description|example|
| --- | --- | --- |
|Customer Name|Customer name that will be added to the invoice|John Doe|
|Email|Customer email that will be added to the invoice|johndoe@mail.com|
|Address Line 1|Customer address line 1|Av. Evergreen|
|Address Line 2|Customer address line 2|742|
|City|Customer city|Springfield|
|Country|Customer country|United States|
|State|Customer state|Oregon|
|Postal Code|Customer postal code|1234|
|Phone|Customer phone|4155550123|
