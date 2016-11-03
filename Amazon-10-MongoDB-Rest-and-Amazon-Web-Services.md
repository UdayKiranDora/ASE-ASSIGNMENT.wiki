### Name:Uday Kiran Dora
### Class Id:48
# Assignment 10

# Questions
1. Create REST services for CRUD operation in MongoDB.
2. Use this REST services and create Web Application which should have following features:

* User can sign up or log in 
* After signup/login, in next page display all the users and details of user 
* Provide options for an update or delete user data 3.Deploy your application on to Amazon instance and share the URL.
Submit the screenshots of the task in the wiki page and post the link for it in README.my file in Github and push the code to Source folder in Github.

## Description
There are two sides in this project.
## 1. Server Side 
   The Server side contains three REST services 
   * One is for getting tags from an Image
   * The second is the classification of the tags returned into categories
   * The third is for generating a Pie Chart for the classified data.

## 2. Client Side
   * The Client Side Contains HTML file for the design and implementation

## The Application is made up of 2 pages
The two Pages are: 
* The Image Input Knowledge generation and Classification Page.
* The second is Graph Generation Page.

  
## Softwares Used 
*  Eclipse IDE is used fro server side programming
*  Apache Tomcat is used for the server hosting
*  WebStorm is used for Client-side HTML programming
*  Brackets is used for Intermediate result generation

# Project
  The Output requires the Cross-Origin Resource Sharing to be Enabled
  Cross-Origin Resource Sharing Plugin is required for the output generation

## Screenshots

This page is the landing page of the application.
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture0.PNG?raw=true)

This the DataBase in the MLab application.
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture1.PNG?raw=true)

Here user details are entered into the registration page.
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture2.PNG?raw=true)

The details entered in the Registration Page are stored in a new document in the database.
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture3.PNG?raw=true)

Now the details used earlier to registered are used to login
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture4.PNG?raw=true)

When the details are entered wrong there is a alert abut failed login
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture5.PNG?raw=true)

When the right details are entered a alert shows up about login success and the page is redirected to the home page.
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture6.PNG?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture7.PNG?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture8.PNG?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture9.PNG?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture10.PNG?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/Capture11.PNG?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/capture12.png?raw=true)


![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%2010/Documentation/capture13.png?raw=true)

# The Link of AWS rest Service
[AWS](http://aselab10.aedcb6btx7.us-west-2.elasticbeanstalk.com/restService/user) http://aselab10.aedcb6btx7.us-west-2.elasticbeanstalk.com/restService/user