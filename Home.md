# Customer App using MongoDB
### Authors
### Name: Rohita Goparaju
### Class id: 8
### Lab id: 6_1

### Name: Sahaja Adavelli
### Class id: 1
### Lab id: 6_1

##  Agenda of the assignment:
The agenda of the assignment is to develop a Customer Application, where the customer's details like the id, name and email address can be added, updated, listed, read and deleted using MEAN stack.

## Design/Implementation:
 We have followed these steps in order to achieve the agenda:
**Step-1:**
We make sure all the pre-requisites are ready before start of the project and below are the technologies/languages used:

* WebStorm IDE
* Node
* Npm
* Expressjs
* Angular
* MongoDB: Firstly, We will be creating a Mongo Account and then creating a cluster in it. For that follow below Process: 
1. Create Account at https://cloud.mongodb.com

add picture here 

2. We need to be setting up the connection security using Create User Name and Password (remember those credentials as they will be useful in future).Then, the setting up is done

add picture here

3. Choose connection method “Connect your Application” in order to build an application with the usage of MongoDB in it. In this page you can see connection string which will be useful to code and connect to MongoDB. 
4. Click on “Collections” and Provide DB name and name of collection.

add picture here

**Step-2:**
We need to create a project using Angular using ng new <AppName> and create the required components under it. The required configurations are to be done in app.routing.module.ts file

**Step-3:**
The code shown below if written for customer listing, adding, updating and deleting.

add picture here

**Step-4:**
Now, the configuration of HTMLClientModule is done by importing the HTTPClientModule inside the _app.module.ts_ file.

**Step-5:**
Inside the src => app folder we have created a file called customer.ts and add the following code to create a model at the front end

add picture here

**Step-6:**
In order to create the angular service file and import the service file into _app.module.ts_. In this service, the code takes care of the data sent using the HTTP post request to the Node.js server and save the data into MongoDB database.

add picture

**Step-7:**
The addCustomer function is created inside createcustomer.component.ts file

add picture

**Step-8:**
Now, inside the api folder, the server.js is where the file contains the code to connect with port number 3000

add picture

**Step-9:**
The MongoDB database is to be connected with our node.js application.

**Step-10:**
Inside the server.js file the code is written in order to connect MongoDB to Node.js file

add picture

## Sample Output:

1. Adding Customer:

add picture

2. View Customer:

add picture

3. Edit Customer:

add picture

4. Deleting Customer:

add picture

## Conclusion:
* Firstly, from this lab exercise we were able to analyze the source code given. 
* Secondly, we did our study on M part of the MEAN stack. 
* Thidly, understood how to create MongoDB in MLab Cloud and implemented the same for the CRUD application for customers. 
* This helped us understand how the complete application from front end can be connected to the back end using a DataBase connectivity. 
* Finally, this exercise helped us in building applications using MEAN stack.