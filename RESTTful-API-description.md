

# RESTful API description
## Overview
We are going to implement a restaurant management API namely "Hunger Me". Basically our API will manage a part of functionalities related to a hotel/restaurant eco system. This will offer functionalities such as Table reservation, Order placing, Inventory management, User management(employee), Customer management and Menu management. The main parties that will interact with our API will be the customer and the Employee (Admin). We are hoping to use token-based authentication in our API by using JWT tokens. We are also hoping to integrate a payment gateway to our API to ease the payment process for the customer.

---


## Main concepts and relations

Customers have the option to place an order selecting one or more items available on the menu. After placing the order, they are allowed to reserve a table in the restaurant as well. Then, the order details and table reservation details are sent to Chef and Cashier respectively. Also, the customer can place orders through the Cashier. The Chef can alert the Cashier as orders are fulfilled and able to access and update the raw material inventory. As the inventory get updated, the menu options available to customers are updated accordingly.
(Diagram added to the Uploads folder)

---

## API uses

Our API hungerMe design and implements to use all kind of restaurants. It facilitates all functionalities which requires to manage restaurant. There are two main users/ clients who benefit from the API. The customers of the restaurant and the employees in the restaurant. Basically, the customers can make reservations for tables according to the availability and they can place orders via this API. On the other hand, restaurant employees can see the reservations, orders made by customers and as well as we have provided functionality to manage their own requirements like inventory and HR.
### Customers:
* Create Account – (View/ Remove/Edit) Account
* Make table reservations - (Create/View/Remove/Edit) reservations
* Place orders - (Create/View/Remove/Edit) orders
* Menus – View Menu

### Restaurant employees:
* Reservation – (create/View/Cancel) reservations
* Orders – (create/View/Cancel) orders
* Inventory - (Add/View/Remove/Edit) Inventory
* Menu – (Add/View/Remove/Edit) Menu
* Employee management - (Add/View/Remove/Edit) Employees

---




## Related work

Related Work
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.
The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.

FOODKIT API (https://www.foodkit.io/restaurant-api-developers) is an API developed for managing online orders of a restaurant. The API offers wide range of functionalities including, but not limited to, online ordering, order delivering, marketing/promotions, loyalty rewards and payments. Some key resources are mentioned below.

|**API Resource** | **Endpoint** | **Type** | **Description** |
|:--------------: |:------------:|:--------:|:---------------:|
|Orders | Track order | GET | This will provide the current status of an order, as well as timestamps for each status transition
|	| Store an order | POST | This will store a confirmed order with detailed information (delivery method, address, telephone number etc.)
|	| Retrieve a quotation | POST | This will retrieve details of a stored order
|Menu	| Menu content | GET | Retrieves the up-to-date representation of the menu
|	| Timestamped menu link | GET | This will provide a URL to the most up-to-date version of the menu and the timestamp since the last update
|	| Inventory closures | GET | This allows listing hidden or out-of-stock inventory items for a specific restaurant branch

According to the documentation of the API, it conforms to the constraints of a pure REST architecture such as, being made up of clients, servers and resources with requests managed through HTTP and being stateless (https://docs.foodkit.dev/).
The FOODKIT API has been adopted by several clients including Nando’s (https://www.nandos.com/), Taster (https://www.taster.com/) to name a few.

---