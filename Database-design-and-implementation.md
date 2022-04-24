# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design

<bloquote>

* Employee model contain all the details of employees. It composed of the columns Id, resturant_id, name, nic, salary, contact_no and the status where Id is the primary key.
* Inventory model contain all the details of Inventories. It composed of the columns id, resturant_id, name, description, qty, created_at and the cloumn updated_at where id the primary key.
* Resturant model contains all the details regarding the resturants. It composed of id, name, address, contact_no, created_at and updated_at columns where id is the primary key.
* Menu model contains all the details regarding menus. It composed of id, name, description, resturant_id, status, created_at, upadted_at clumns where id is the primary key
* Reservation model contains all the details regarding reservations. It composed of id, user_id, description, resturant_id, date, from_time, to_time, created_at columns where id is the primary key
* User model contains all the details regarding userss. It composed of id, name, email, contact_no, password, address, type columns where id is the primary key


<br/>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>


---

* User model contains all the details regarding users. It composed of id, name, email, contact_no, password, address, type columns where id is the primary key.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |User table primary key |Unique, Not Null| Primary Key|
| name | varchar(255) | String | User's name | Not Null | | 
| email | varchar(255) | String | User email | Not Null || 
| contact no | varchar(255) | String | User's contact no | | |
| password | varchar(255) | String | User's password | Not Null | |
| address | varchar(255) | String | User's address | | |  
| type | int2 | Tiny integer | User's type | Not Null | | 
| restaurant id | UUID | UUID | Restaurant ID |  | Foreign Key |
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | |  

* Restaurant model contains all the details regarding the restaurants. It composed of id, name, address, contact_no, created_at and updated_at columns where id is the primary key.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |Resturant table primary key |Unique, Not Null| Primary Key|
| name | varchar(255) | String | Restaurant name | Not Null | | 
| contact no | varchar(255) | String | Restaurant contact no | | |
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | |  

* Menu model contains all the details regarding menus. It composed of id, name, description, restaurant_id, status, created_at, upadted_at columns where id is the primary key

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |Menu table primary key |Unique, Not Null| Primary Key|
| name | varchar(255) | String | Menu name | Not Null | | 
| description | varchar(255) | String | Menu description | | |
| restaurant id | UUID | UUID | Restaurant ID |  | Foreign Key |
| type | int2 | Tiny integer | User's type | Not Null | |
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | | 


* Oder model contains all the details regarding orderss. It composed of id, user_id, resturant_id, menu_id, status, total, qty columns where id is the primary key

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |Order table primary key |Unique, Not Null| Primary Key|
| user id | UUID | UUID | user id | Not Null | Foreign key | 
| menu id | UUID | UUID | Menu id | Not Null | Foreign key |
| restaurant id | UUID | UUID | Restaurant ID |  | Foreign Key |
| total | int4 | Double | Order total |  |  |
| status | int2 | Tiny integer | User's type | Not Null | |
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | | 

* Employee model contain all the details of employees. It composed of the columns Id, resturant_id, name, nic, salary, contact_no and the status where Id is the primary key.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |Employee table primary key |Unique, Not Null| Primary Key|
| restaurant id | UUID | UUID | Restaurant ID |  | Foreign Key |
| name | varchar(255) | String | Employee name | Not Null | | 
| nic | varchar(255) | String | Employee NIC |  || 
| salary | int4 | Double | Employee Salary |  || 
| contact no | varchar(255) | String | Employee contact no | | |
| status | int2 | Tiny integer | User's type | Not Null | |
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | | 

* Inventory model contain all the details of Inventories. It composed of the columns id, restuarant_id, name, description, qty, created_at and the column updated_at where id the primary key.


|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |Inventory table primary key |Unique, Not Null| Primary Key|
| restaurant id | UUID | UUID | Restaurant ID |  | Foreign Key |
| name | varchar(255) | String | Inventory name | Not Null | | 
| description | varchar(255) | String | Inventory description | | |
| qty | int4 | Integer | Quantity |  || 
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | | 


* Reservation model contains all the details regarding reservations. It composed of id, user_id, description, restaurant_id, date, from_time, to_time, created_at columns where id is the primary key


|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| id |UUID| UUID |Reservation table primary key |Unique, Not Null| Primary Key|
| user id | UUID | UUID | user id | Not Null | Foreign key | 
| restaurant id | UUID | UUID | Restaurant ID | Not Null | Foreign Key |
| reservation date | date | Date | Reservation date | Not Null |  |
| from time | time | Time | From Time | Not Null | |
| to time | time | Time | To Time | Not Null | |
| created at | TimeStamp | Date & Time | Created time | Not Null | |  
| updated at | TimeStamp | Date & Time | Updated time | Not Null | | 


![DB diagram](https://github.com/hendalage/HungerMe/blob/dev/uploads/diagram.jpeg)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 