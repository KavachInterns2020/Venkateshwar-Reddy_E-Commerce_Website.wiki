# Use Case Diagram
3 Actors involved.
* ## Customer
  Customer can do various activities like view and edit profile, search products, update cart and bill payment.
* ## Admin
  Admin adds or delete products, update products, manage accounts, update inventory.
* ## Shipping clerk
  Delivers the product and update inventory.

# Flow Diagram
At the top level of an eCommerce process flow, the following can be easily identified:
* Customer places an order in your eCommerce system
* Order details are extracted from your eCommerce system and entered into your business software
* Order is passed to the vendor to process.

# Sequence Diagram
It shows interaction between the actors and website during each step of action.

# ER Diagram
ER diagram describes the different tables used in back end and the relationship between them.
* ## Login
  It contains Admin and Customers login credentials.
* ## Admin
  It contains Admin's details.
* ## customer
  It contains customer details.
* ## Product
  It contains the details of all products which is updated by Admin and details are used by Customers.
* ## Vendor
  It contains the details of the vendors.
* ## Order
  It contains the details of all the orders made by the customers with delivery date as well.
