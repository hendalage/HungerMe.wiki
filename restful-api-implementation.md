# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all implemented resources. Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the Minimum requirements section from the Project work assignment. <em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Reservation Item|/api/reservation/update/{string:id}|For making table reservation|GET, POST, PUT, DELETE|GET, POST, PUT, DELETE|
|Reservation Collection|/api/reservation/list/{uuid:id}| For making table reservation |  GET, POST, PUT, DELETE   |GET, POST, PUT, DELETE|
|Orders Item |/api/order/{string:order_id}| For making orders            |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE             |
|Orders Collection | /api/oder/list/{uuid:restaurant_id}   | For making orders            |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE             |
|Inventory Item | /api/inventory/{string:inventory_id}| For managing raw material inventrories  |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE  |
|Inventory Collection | /api/inventory/list/{uuid:restaurant_id}   | For managing raw material inventrories  |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE  |
|Menu Item |/api/menu/{string:menu_id} | For managing menu items    |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE             |
|Menu Collection |/api/menu/list | For managing menu items |  GET, POST, PUT, DELETE | GET, POST, PUT, DELETE |
|Restaurant Item |/api/restaurant/{string:restaurant_id} | For managing restaurants   |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE |
|Restaurant Collection |/api/restaurant/list  | For managing restaurants   |  GET, POST, PUT, DELETE   | GET, POST, PUT, DELETE             |
|User Collection |/api/user | For managing the users     |  GET, POST                | GET, POST              |
|Login Collection|/api/login | For managing the users     |  GET, POST                | GET, POST              |
---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, and Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in Deadline 4.
</bloquote>

</details>

---

:pencil2: *Write your text here*<br>
**Addressability**- Each resource in the API can be addressed through a unique identifier.For an example oder resource have and end point to get the lists of oders in a specific restaurant by giving a unique restaurant_id.http://127.0.0.1:5000/order/list/3a9e5c1a-acdb-450c-a85d-dfcaface1976 and 
http://127.0.0.1:5000/order/list/http://127.0.0.1:5000/order/list/3a9e5c1a-acdb-450c-a85d-dfcaface1977 will give two different lists.
All the resources are addressible though unique identifiers to achieve different tasks.

1. Reservation- using a unique code API provide the ability to get all the items ina reservation, Add, update,delete and get resevation. 
   get items = api/reservation/list/user_id 
   add resevation = api/reservation/user_id1
   delete resevation = api/reservation/user_id4 
   update resevation= api/reservation/update/user_id5

2. Order- using a unique code API provide the ability to Add, update,delete and get oder details. 
   get order = api/order/order_id
   delete order = api/order/order_id 
   update order= api/order/update/order_id

3. Inventory- using a unique code API provide the ability to update,delete and get inventory details. 
   get inventory = api/inventory/inventory_id
   delete inventory = api/inventory/inventory_id 
   update inventory = api/inventory/update/inventory_id

4. Restaurant- using a unique code API provide the ability to update,delete and get restaurant details. 
   get restaurant = api/restaurant/restaurant_id
   delete restaurant = api/restaurant/restaurant_id 
   update restaurant = api/restaurant/update/restaurant_id

5. Menu- using a unique code API provide the ability to update,delete and get menu details. 
   get menu = api/menu/menu_id
   delete menu = api/menu/menu_id 
   update menu = api/menu/update/menu_id <br>

**unifrom interface**- Here we have to follow HTTP methods for actions and follow HTTP standards for 
the implementation of those actions. Here we ahve used HTTP protocol methods GET, POST
PUT, DELETE

1. GET will return the resource representation

   OderCollection has a GET method that will return oder lists of a resturant
   OderItem has a GET method that will return details of a specific oder with the oder_id given in the URI

2. PUT will change the state of a resource 

   OderItem resource has a PUT method that will edit the oder provided with the URI parameter

3. POST will use to create resources 

   OderItem resource has a POST method that will add a new oder

4. DELETE will remove a resource from the server

   OderItem resource has a DELETE method that will delete a oder mentioned in the URI parameter
   Similar to the order resource all the other resources have there own GET, PUT, DELETE, POST methods implemeneted.

**Statelessness**-This principle states that client session data should not be stored on the server-side. To track the user logins we are using API tokens. A JWT token is generated when the user logs in. User can use this generated token to communicate with the API. The token should be passed inside the request header. 




---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *Write your text here*<br>

|  Parameter           | Explanation  | Example              | Converter            | Converts to |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|{user_id}       | id of a user          |  2e811150-31fc-47fe-9b5c-cc3ad4a8d590    |UserConverter|User Object by finding the DB record by id and deserializing. Returns 404 Error if no User is found           |
|{Menu_id}       | id of a given menu    |  2a31bf85-e61d-4fd0-8bfa-b676bc14fe50    |MenuConverter|Menu Object by finding the DB record by id and deserializing. Returns 404 Error if no Menu is found                   |
|{Reservation_id |  id of a reservation  |  49b9deb3-0258-405f-ac0f-6382a7994664    |ReservationConverter|Reservation Object by finding the DB record by id and deserializing. Returns 404 Error if no Reservation is found              |
|{Order_id}      | id of a order         |  2a911d1c-23e8-421b-be71-86ad6a62b607    |OrderConverter|Order Object by finding the DB record by id and deserializing. Returns 404 Error if no Order is found                   |
|{Restaurant_id} |  id of a restaurant   |  3a9e5c1a-acdb-450c-a85d-dfcaface1976    |RestaurantConverter|Restaurant Object by finding the DB record by id and deserializing. Returns 404 Error if no Restaurant is found              |
|{Inventory_id}  | id of an inventory    |  3dd460f0-a412-45d6-897d-06fa57f2327d    |InventoryConverter|Inventory Object by finding the DB record by id and deserializing. Returns 404 Error if no Inventory is found                |
---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *Write your text here*<br>
**Order JSON schema**

Order JSON schema validation is performed on POST and PUT operations

"user_id","restaurant_id" are required attributes
optional attributes are allowed null values

<details>
<summary>
schema 
</summary>
<code style="display: block">
schema = {
            "type": "object",
            "required": ["user_id", "restaurant_id"]
        }
        props = schema["properties"] = {}
        props["user_id"] = {
            "description": "User_id",
            "type": "string"
        }
        props["restaurant_id"] = {
            "description": "Restaurant id",
            "type": "string"
        }
        props["menu_id"] = {
            "description": "Menu id",
            "type": "string"
        }
        props["qty"] = {
            "description": "Quantity",
            "type": "number"
        }
        props["status"] = {
            "description": "order status",
            "type": "number"
        }
</code>

</details>


**Menu JSON schema**

Menu JSON schema validation is performed on POST and PUT operations

"name","restaurant_id" are required attributes
optional attributes are allowed null values

<details>
<summary>
schema 
</summary>
<code style="display: block">
schema = {
            "type": "object",
            "required": ["name", "restaurant_id"]
        }
        props = schema["properties"] = {}
        props["name"] = {
            "description": "Menu name",
            "type": "string"
        }
        props["description"] = {
            "description": "Menu description",
            "type": "string"
        }
        props["restaurant_id"] = {
            "description": "Restaurant id",
            "type": "string"
        }
</code>

</details>


**Reservation JSON schema**

Reservation JSON schema validation is performed on POST and PUT operations

"user_id","restaurant_id" are required attributes
optional attributes are allowed null values

<details>
<summary>
schema 
</summary>
<code style="display: block">
schema = {
            "type": "object",
            "required": ["user_id", "restaurant_id"]
        }
        props = schema["properties"] = {}
        props["user_id"] = {
            "description": "Reserved user",
            "type": "string"
        }
        props["description"] = {
            "description": "Item description",
            "type": "string"
        }
        props["restaurant_id"] = {
            "description": "Restaurant id",
            "type": "string"
        }
</code>

</details>


**Inventory JSON schema**

Inventory JSON schema validation is performed on POST and PUT operations

"name","restaurant_id" are required attributes
optional attributes are allowed null values

<details>
<summary>
schema 
</summary>
<code style="display: block">
schema = {
            "type": "object",
            "required": ["name", "restaurant_id"]
        }
        props = schema["properties"] = {}
        props["name"] = {
            "description": "Item name",
            "type": "string"
        }
        props["description"] = {
            "description": "Item description",
            "type": "string"
        }
        props["restaurant_id"] = {
            "description": "Restaurant id",
            "type": "string"
        }
</code>

</details>




---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*<br>
There are two types of users currently in the system. Admins and Employees

Admins have the privilege to perform GET,PUT,POST,DELETE operations on all the resources

Employees only have the ability to GET,PUT operations to their own resources Ex: update their information.
We use JWT token based authentication to authenticate users when logged in. 


---

## Resources allocation
|**Task** | **Student**|
|:------: |:----------:|
|implementation|Ashan Chameera|
|implementation|Chathushaka Hendalage | 
|implementation|Piushana Abeygunawardena|  
|implementation|Nisita Weerasinghe| 
  


