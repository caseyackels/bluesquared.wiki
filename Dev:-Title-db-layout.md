**Addresses**  
_This is a table to hold static information._  
  
HistoryID  
Company  
Attention (Move to Shipping Orders)  
Address1  
Address2  
Address3  
City  
State  
Zip  
Country  
Phone  
DistributionType  
Notes  


**ShippingOrders**  
_This is a table that holds dynamic data. Data that will vary between jobs._  
  
ShippingOrder_ID  
JobInformationID  
AddressID  
Hidden  
Versions (this is the id)  
ShipDate  
Quantity  
ShipVia (move to Addresses)  
ArriveDate  
ContainerType (move to Addresses)  
PackageType  (move to Addresses)  
ShippingClass  (move to Addresses)  