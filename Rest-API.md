# Lab 7 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop an application which displays and stores customers data and to create an API using nodejs to perform CRUD operations on Customers Data and store the data in MongoDB

### Languages Used:

HTML, CSS, Typescript, Javascript

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Bootstrap-4, Angular-7.2.3, Node, Express

### Database

MongoDB

### Introduction:

The application will list all the customers data and will allow to create, read, update and delete customer's data stored in MongoDB. 

### Design/Implementation:

**Develop Angular Project:**

In order to create a Angular project we have followed below steps:
1. Created new angular project using command: **ng new customerAppUI**. This will create all the files and install packages required for any angular project.
2. Navigate to project directory: **cd customerAppUI**
3. Installed tsLint using command: **npm install tslint typescript**
4. Installed Express : **npm install express --save**.
5. Installed mongoose for mongoDB : **npm install mongoose --save**.
6. Installed Bootstrap using command: **npm install bootstrap**
7. Added customers, customer-create, customer-update and customer-delete components in project using command: **ng generate component customers** , **ng generate component customer-create** , **ng generate component customer-update**, **ng generate component customer-delete**
8. Added customerModel.js file in models folder to define schema of Database.
9. Added customer.js file in routes folder to add routes.
10.Created dbConfig.js file and added mongoDb connection string and created server.
11.In order to make server run from dbConfig.js, opened package.json file and updated start value to **ng build && node dbConfig.js**

MongoDB:

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/db.png)

**UI Design:**

The application has four main components

**1. List Customers**:

This is the default page of the application. The page will display the list of all the customers added so far. Customers details are displayed in a grid. At the top of the page user will have a button to add new customer. Each row in grid will display basic information of each customer along with edit and delete button to update or delete customer's data. 

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_list.png)

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_html.png)

**2. Add Customer**: 

From the landing page once user clicks on 'Add customer' button, this page will open up. The page contains a form for the user to fill the customer's information (First Name, Last Name, Email, Address, Phone number). Once user fills all the information and click on Add customer button, customer's data will be stored in mongoDB and user will be redirected to home page which will list all the customers along with the newly created customer.

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer-create.png)

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/create_html.png)

**3. Edit Customer**:

From landing page if user clicks on edit button in any row, the update page will open up with update form pre populated with customer's data that user wants to update. On clicking on update customer button, customer's data will be stored in DB and user will be redirected to home page which will list all the customers data along with the updated data.
 
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer-edit.png)

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/update_html%20.png)

**4. Delete Customer**:

Home page provides option to delete a customer data from the grid. Each row has delete button. If any user clicks on delete button of any row, the row will be deleted permanently.

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer-delete.png)

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_html.png)

**Code:**

**Customer Service:**

We have implemented service for accessing Rest API.

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/service1.png)

![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/service.png)

**DBConfig:**

Configured Express in the file and created server on port 4000. Added connection string of DB in the file.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/dbconfig.png)

**Customer Model:**

In this file we have created model for mongoDB collection for customers
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/dbschema.png)

**Customer Route:**

In this file we have added routes for accessing customer data via REST API.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_route.png)

**Customer List and Delete**

This file contains the logic to display all the customers and delete any customer from DB.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/customer_ts.png)

**Create Customer**

This file has logic to create new customer and store it in DB
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/create_ts.png)

**Update Customer**

This file contains logic to update the existing customer data and store the same in DB.
![](https://github.com/naveenamadepally13/customerAppUI/blob/master/Screenshots/update_ts.png)

**Contribution**

**Naveena Madepally -17**

1. Setup the project repository.

2. Added DB configs and server configuration in project.

3. Implemented Update and delete functionality.

4.Added UI for customer details grid.

5. Documentation. 

**Neha Navgale - 19**

1. Setup the APP and basic installations.

2. Created mongoDB cluster and added schema and routing in project.

3. Implemented add and list functionality

4. Added UI for customer add form.

5. Documentation

**Conclusion:**
While working on this assignment we learned about creating REST API using Node and perform CRUD operation from angular application.