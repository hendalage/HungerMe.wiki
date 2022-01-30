# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
We are going to implement a restaurant management API namely "Hunger Me". Basically our API will manage a part of functionalities related to a hotel eco system. This will offer functionalities such as Table reservation, Oder placing, Inventory management, User management(employee), Customer management and Menu management. The main parties that will interact with our API will be the customer and the Employee (Admin). We are hoping to use token-based authentication in our API by using JWT tokens. We are also hoping to integrate a payment gateway to our API to ease the payment process for the customer.

---


## Main concepts and relations

Customers have the option to place an order selecting one or more items available on the menu. After placing the order, they are allowed to reserve a table in the restaurant as well. Then, the order details and table reservation details are sent to Chef and Cashier respectively. Also, the customer can place orders through the Cashier. The Chef can alert the Cashier as orders are fulfilled and able to access and update the raw material inventory. As the inventory get updated, the menu options available to customers are updated accordingly.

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
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 