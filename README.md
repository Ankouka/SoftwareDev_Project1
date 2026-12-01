This is the first software project I worked on with my team in our Software Devlopment class.
Here is the decription of this software project:

**Windoors** is a small company that builds windows and doors that can be ordered by pre-registered resellers. The company wants to simplify the process by which resellers enter new purchase orders. Your team has been hired to implement a web app that meets the requirements described in this document.

Considering that the requirements for the **Windoors** web app are well understood and that the size of the project is relatively small, it was determined that the **waterfall** process model will be used in the development of this system. Each phase of the project is described in more detail next. The project is to build a web app that allows Windoors's resellers to place new orders for doors and windows. The web app will simplify how orders are placed and, consequentially, increase the company's revenue. 

## Objectives 

* Simplify how orders are placed.
* Manage and track orders.
* Maintain the products catalog.

## Features 

1. Users (resellers and admin) must be able to authenticate themselves. 
2. Resselers must be able to place new orders through the platform.
3. Resselers must be able to track their own orders. 
4. Admin users must be able to change the status of any order. 
5. Admin users should be able to update the products catalog. 

## Contraints 

* A working version with all required functionalities (the ones specified with a **must**) is expected to be delivered in 2 weeks. 
* The implementation team must have from 3 to 5 members. 
* The software must be implemented in **Python** and based on **Flask** and **SQLAlchemy**. 
* **SQLite** can be chosen as the database. 

## Assumptions 

* **Windoors** will provide the current products catalog for the initial database load. 
* **Windoors** will also provide a list of admin users for the initial database load. 

# Planning Phase

## Schedule 

Estimate a schedule for this project by completing the table below. 

|Phase|Task|Start|End|Duration|Deliverable|
|---|---|---|---|---|---|
|Modeling|Requirements Analysis|09/27/23|09/27/23|1 days|Use Case Diagram|
|Modeling|Data Model|09/27/23|09/30/23|4 days|Class Diagram|
|Construction|Coding|09/30/23|10/05/23|6 days|Code|
|Construction|Testing|10/05/23|10/08/23|3 days|Test Report|
|Deployment|Delivery|10/0/23|10/08/23|1 days|Final Commit/Push|

## Team Roles

Assign roles for each member of the team by completing the table below. 

|Name|Role(s)|
|--|--|
|Jaylon|manager,developer,|
|Seth|developer,|
|Ben|developer|
|Aaron|developer,tester|
|Ricardo|developer,documenter|
# Modeling Phase

## Requirements Analysis 

Based on the description given for this project, complete the requirements analysis by building a use case diagram using UML.
![Use Case](static/images/Use_Case.png)
```plantuml
@startuml
left to right direction
:reseller:
:admin:
package system{

 

  :reseller: --> (Sign Up)
  :reseller: --> (Sign In)
  :admin: --> (Sign In)
  :reseller: --> (Place Order)
  :reseller: --> (Cancel Order)
  :reseller: --> (View Orders)
  :admin: --> (View Orders)
  :reseller: --> (View Product Catalog)
  :admin: --> (Maintain Product Catalog)
  (Place Order) ..> (Add Items) : includes
  :admin: --> (Update Order Status)
  :admin: --> (View Product Catalog)
  :admin: --> (Cancel Order)
}
@enduml
}
```
## Data Model 

Based on the description given for this project, complete the data modeling by building a class diagram using UML. At a minimum, your data model should contemplate the following entities (with the listed attributes):

* User: email, password, creation date. 
* Reseller User: company, address, phone, website. 
* Admin User: name, title
* Product: code, description, type (window or door), available (true/false), price
* Order: number, creation date, items, status (new, accepted, delivered, completed)
* Item: order number, sequential number, product code, quantity, and specs (width, height, etc)
![UML](static/images/UML.png)
```plantuml
@startuml
class User{ 
    -email: String
    -password: String
    -creation date: Date
    +Sign In()
    +Sign Out()
    +Sign Up()
}

User "1" <|--"n" Reseller_User: Inheritance
class Reseller_User { 
    -company: String
    -address: String
    -phone number: String
    -website: String
    +Sign In()
    +Sign Out()
    +Sign Up()
    +PlaceOrder()
    +ViewOrders()
    +CancelOrder()
    +ViewCatalog()
}

User <|-- Admin_User: Inheritance
class Admin_User { 
    -name: String
    -title: String
    +Sign In()
    +Sign Out()
    +ViewOrders()
    +CancelOrder()
    -ChangeOrder()
    +ViewCatalog()
    -UpdateItem()
    -AddItem()
    -RemoveItem()
  }

Product "1"<-- "1" Item: ordered
class Product{
    -code: String
    -description: String
    -type: String
    -available: Boolean
    -price: Float
}

Order "1" --> "n"Item: contains
class Order{
    -number: Int
    -creation date: Date
    -items: Item[]
    -status: String
}

class Item{
    -order number: Int
    -sequential number: Int
    -product code: String
    -quanity: Int
    -specs: String
}

note top of Product: Products
note "Order and Items" as N1
note "User Types" as N2
N1 .. Order
N1 .. Item
N2 .. User
N2 .. Reseller_User
N2 .. Admin_User
@enduml
```


### Sequence Diagrams: 

Reseller Sequence:
![Sequence 1](pics/Seq1.png)
```plantuml
@startuml


participant User 
entity website
database catalog
database orders

User --> website: start order
website <--> catalog: show list of all available items
User --> website: select quantity of available items to purchase
website --> orders: create order with list of selected items
orders --> catalog: if success, reduce stock quantity of items in order


@enduml
```
Admin Sequence:
![Sequence 1](pics/Seq2.png)
```plantuml
@startuml


participant AdminUser 
entity website
database catalog
database orders

AdminUser --> website: create new item via form
website --> catalog: add new item to catalog
AdminUser --> website: remove item from catalog list
website --> catalog: remove item from database
website --> orders: remove item from any orders item was in and update data
AdminUser --> website: edit/delete a user's order
website --> orders: find order by number and apply admin's changes
orders --> catalog: apply item changes to stock quantities


@enduml
```

## Baseline Implementation

Create a baseline for your application in **Flask** so that it is possible for users to authenticate and navigate through all pages, but using fake (hard-coded) data. This will allow the page design to be done before the actual implementation. 

# Implementation Phase

**STOP!** Do not start the implementation before presenting what you have done so far to your instructor. This is a required check-point of your project. 

# Testing Phase

At this point you are not expected to write automated tests.  Instead, you are asked to run manual tests and complete a report using the table below. 

| Functionality Tested                                   | Date     | Time     |Result|
|--------------------------------------------------------|----------|----------|--|
| Sign Up                                                | 10/05/23 | 4:00 PM  |passed|
| Sign In                                                | 10/05/23 | 4:14 PM  |passed|
| Sign Out                                               | 10/05/23 | 4:18 PM  |passed|
| User can create an order                               | 10/06/23 | 10:50 PM |passed|
| User can track order in the menu                       | 10/06/23 | 11:30 PM |passed|
| Admin can create an item                               | 10/07/23 | 6:13 PM  |passed|
| Admin can change status                                | 10/07/23 | 7:23 PM  |passed|
| Admin can use images in the create item                | 10/07/23 | 6:13 PM  |passed|
| Cannot create user with same ID as existing user       | 10/08/23 | 9:23 PM  |passed|
| Cannot create item with the same ID as existing item   | 10/08/23 | 9:24 PM  |passed|
| Cannot create order with the same ID as existing order |10/8/23| 9:29 PM  |passed|


# Deployment Phase

Commit and push your project using "final submission" as the commit message. 

In addition, each student will receive a form to evaluate the members of their team and to self-evaluate themselves.  

# Admin User
To access admin features, create a admin account by using the admin credentials,  id = admin, password = qwerty_4321@.
You can also manually change the admin credentials in the routes.py file

# Instructions
Create a virtual environment in the VS Code Terminal. Use this command in the terminal to create virtual environment, py -3.11 -m venv .venv

Install the programs and tools from the requirement.tx. Use this command in the terminal, .\.venv\Scripts\python.exe -m pip install -r requirements.txt    

Create a Secret Key in the terminal, Use this command in the terminal, $env:SECRET_KEY =""     

Run and open the web application by using this command in the terminal, .\.venv\Scripts\python.exe -m flask --app app:app run --debug      