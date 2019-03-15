# Lab 7 Assignment

### Team: 3-2

### Team Members:

**Name**: Neha Navgale **Class ID**: 19

**Name**: Naveena Madepally **Class ID**: 17

### Assignment Objective:

The purpose of this assignment is to develop an application to perform CRUD operations on Customers Data and create an API using nodejs to store the data in MongoDB.

### Languages Used:

HTML, CSS, Typescript, Javascript

### Tool Used: 

WebStorm, GitHub

### Framework Used:

Bootstrap-4, Angular-7.2.3, Node, Express

### Database

MongoDB

### Introduction:

The APP will list all the customers data and will allow to create, read, update and delete customer's data stored in MongoDB. 

### Design/Implementation:

**Develop Angular Project:**

In order to create a Angular project we have followed below steps:
1. Created new angular project using command: **ng new customerAppUI**. This will create all the files and install packages required for any angular project.
2. Navigate to project directory: **cd customerAppUI**
3. Installed tsLint using command: **npm install tslint typescript**
4. Installed Express : **npm install express --save**.
5. Installed Express : **npm install mongoose --save**.
6. Installed Bootstrap using command: **npm install bootstrap**
7. Added customers, customer-create, customer-update and customer-delete components in project using command: **ng generate component customers** , **ng generate component customer-create** , **ng generate component customer-update**, **ng generate component customer-delete**
8. Added customerModel.js file in models folder to define schema of Database
9. Added customer.js file in routes folder to add routes
10.Created dbConfig.js file and added mongoDb connection string and created server
12 In order to make server run from dbConfig.js, opened package.json file and replaced start value to **ng build && node dbConfig.js**

**UI Design:**

The application has four main components

**1. List Customers**:

This is the default page of the application. The page will display the list of all the customers added so far. Customers details are displayed in a grid. At the top user will have a button to add new customer. Each row will display basic information of each customer along with edit and delete button to update or delete customer's data. 

**2. Add Customer**: 

From the landing page once user clicks on 'Add customer' button, this page will open up. The page contains a form for the user to fill the customer's information (unique ID, First Name, Last Name, Email, Address, Phone number). Once user fills all the information and click on Add customer button, customer's data will be stored in mongoDB and user will be redirected to home page which will list all the customers along with the newly created customer.

**3. Edit Customer**:


**4. Delete Customer**:


Below is the screenshot of HTML and CSS code:

TypeScript Code:

Service:


**Validation:**

**Issues:**

**Conclusion:**
