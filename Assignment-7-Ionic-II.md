### Name:Uday Kiran Dora
### Class Id:48
# Assignment 7
## Question:
Extend your application created in Lab tutorial 5 with the following:
* Use at least one cordova plugin related to your project
* Use Yslow to analyse the performance of all your htmls
* Deploy your application to your android device


# Ionic Application - Maps the International Space Station with coordinates.
(Uses Location Plugin to plot the Locus of coordinates from user) 

## Description
The Application is a combination of 5 pages namely 
* Login Page
* Registration Page
* Location Plugin Page
* Distance from user page (Plots Locus Points)
* Mapping ISS page with live feed from youtube API

### Login Page
The Login page is used to access the content of the application. The user details are the validation that the user has right to access the content of the application. It contains 2 fields namely 
1. username 
2. password 
2 buttons one for login and one for register

### Registration Page
The Registration page is used to register the user. The registration page contains 3 fields namely 
1. username 
2. Password 
3. Confirm password.

### Location Plugin Page
The location plugin page uses ngCorodova **GeoLocation Plugin** to point the user's current location in form of Latitude and longitude coordinates. 

### Distance from User Page (Plots Locus Points)
The coordinates of Latitude and Longitude from the previous page are used here 

### Mapping Page
The mapping page maps the current location of International Space Station on a google map.

### The Permissions used are 
* Location Permission (Fine location & Coarse Location)
* 

### The APIs used are 
* Youtube API
* ISS Rest API
* Google spherical latitude and longitude distance calculator (google.maps.geometry.spherical.computeDistanceBetween)

## Screenshots
# Android
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/0.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/1.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/1-1.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/2.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/3.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/4.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/5.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/6.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/7.png?raw=true)
# Ionic on Windows
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/8.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/9.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/10.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/11.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/12.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/13.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/14.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/15.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/16.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/17.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/18.png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/19.png?raw=true)
# Testing Using Yslow
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t1.PNG?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t2.PNG?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t3.PNG?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t3.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t4.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t5.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t6.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t7.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t8.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t9.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t10.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t11.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t12.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t13.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t14.Png?raw=true)
![](https://github.com/UdayKiranDora/ASE-ASSIGNMENT/blob/master/Assignment%207/Documentation/t15.Png?raw=true)