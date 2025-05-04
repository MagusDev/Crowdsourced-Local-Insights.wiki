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
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---



### User Table
This model includes the information about each user in the system both the presented information to other users and also information needed for authentication.


|       **Name**        |               **Type**               |       **Restrictions**        |                    **Description**                    |           **Characteristics**           |       **Links**       |
| :-------------------: | :----------------------------------: | :---------------------------: | :---------------------------------------------------: | :-------------------------------------: | :-------------------: |
| Name of the attribute |            Attribute type            | Values that the type can take |             Description of the attribute              |          Uniquenes, default...          | keys and foreign keys |
|          id           |                 Int                  |           Not NULL            |                  unique ID of users                   |         unique, Auto Increment          |      primary key      |
|       username        |              string(32)              |           Not NULL            |                   username of users                   |            unique, required             |           -           |
|         email         |              string(64)              |           Not NULL            |                email of user for login                |            unique, required             |           -           |
|         phone         |                 Int                  |               -               | phone number of user (international format without +) |            unique, optional             |           -           |
|       password        |              string(64)              |           Not NULL            |                                                       |           required, encrypted           |           -           |
|      first_name       |              string(32)              |           Not NULL            |                  first name of users                  |                required                 |           -           |
|       last_name       |              string(32)              |               -               |                  last name of users                   |                    -                    |           -           |
|     created_date      |               DateTime               |           Not NULL            |               user account created date               |              default Now()              |           -           |
|     modified_date     |               DateTime               |           Not NULL            |            user account last modfied date             |   default Now(),<br>onUpdate = Now()    |           -           |
|        status         | ENUM("active", "inactive", "banned") |           Not NULL            |               The status of the account               |             default active              |           -           |
|         role          |         ENUM("user","admin")         |           Not NULL            |                 The role of the user                  |              default user               |           -           |
|    profile_picture    |                string                |           Not NULL            |                picture of user profile                | has system default img(encoded base_64) |           -           |

### Insights table
This model includes information about each insight, including content and location and connection to the user.
 
|       **Name**        |    **Type**    |               **Restrictions**                |                    **Description**                     |        **Characteristics**         |        **Links**         |
| :-------------------: | :------------: | :-------------------------------------------: | :----------------------------------------------------: | :--------------------------------: | :----------------------: |
| Name of the attribute | Attribute type |         Values that the type can take         |              Description of the attribute              |       Uniquenes, default...        |  keys and foreign keys   |
|          id           |      Int       |                   Not NULL                    |                  unique ID of Insight                  |       unique, Auto Increment       |       primary key        |
|         title         |  string(128)   |                   not NULL                    |                    title of insight                    |              required              |            -             |
|      description      |  string(1024)  |                       -                       |                 content of the insight                 |                 -                  |            -             |
|       longitude       |     Float      |        not NULL<br>between -180 and 180         |            longitude of the location on map            |              required              |            -             |
|       latitude        |     Float      |       not NULL<br>between -90 and 90        |            latitude of the location on map             |              required              |            -             |
|         Image         |     string(128)     |                       -                       |         User uploaded image related to insight         |              optional              |            -             |
|     created_date      |    DateTime    |                   Not NULL                    |                 insight  created date                  |           default Now()            |            -             |
|     modified_date     |    DateTime    |                   Not NULL                    |               insight last modfied date                | default Now(),<br>onUpdate = Now() |            -             |
|        creator        |      int       |                   Not NULL                    |                 creator of the insight                 |              required              | Foreign key for user(id) |
|       category        |   string(64)   |                       -                       |                category of the insight                 |              optional              |            -             |
|      subcategory      |   string(64)   | category is Not NULL \|\| subcategory is NULL | the subcategory of the insight under specific category |              optional              |            -             |
|     external_link     |  string(512)   |                       -                       |        related external link submitted by user         |              optional              |            -             |
|        address        |  string(128)   |                       -                       |        detailed address added by user if needed        |              optional              |            -             |



### Feedback table

This model includes the information about the feedback and connection to the insight and user who submitted it.

|        *Name*         |     *Type*     |         *Restrictions*          |               *Description*                |                *Characteristics*                 |          *Links*           |
| :-------------------: | :------------: | :-----------------------------: | :----------------------------------------: | :----------------------------------------------: | :------------------------: |
| Name of the attribute | Attribute type |  Values that the type can take  |        Description of the attribute        |              Uniquenes, default...               |   keys and foreign keys    |
|          id           |      INT       |            Not NULL             |    Unique identifier for each feedback     |              unique, auto increment              |        Primary key         |
|        user_id        |      INT       |            NOT NULL             |       ID of the user giving feedback       |                     required                     |  foreign key to user(id)   |
|      insight_id       |      INT       |            NOT NULL             | ID of the insight being rated/commented on |                     required                     | foreign key to insight(id) |
|        rating         |      INT       | NULL or numbers between 1 and 5 |            Numeric rating (1-5)            |                     optional                     |                            |
|        comment        |  string(512)   |                -                |                User comment                | optional but required when rating does not exist |                            |
|     created_date      |    DATETIME    |                -                |          Date feedback was given           |                  default Now()                   |                            |
|     modified_date     |    DATETIME    |                -                |           Last update timestamp            |        default Now(),<br>onUpdate = Now()        |                            |




:pencil2: *Do not forget to include a diagram presenting the relations*
![alt text](uploads/448d6edbd82d4784e9aff04dcbb1c60c/E-R_diagram.png)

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
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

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

## Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Database design|Everyone together|4h| 
|User table implementation|Touko|1.5h|
|Feedback table implementation|Mohammad|1h| 
|Insights table implementation|Xiru|1.5|  
|Final checks|Touko|0.5h| 
