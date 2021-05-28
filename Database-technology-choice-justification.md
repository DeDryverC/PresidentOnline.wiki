# Comparison of Backend technology choices : 
## MongoDB : 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Flexibility
* Scalability
* Simplicity
* Performance


### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* Joins in MongoDB is not easy
* Indexing  is slow and MongoDB will operate at very low speed


### Used by : 
* Forbes
* Toyota
* Sanoma

## MariaDB: 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Frequent security releases
* You can install and run WordPress with MariaDB
* Great monitoring
* Performance stability
* Multiple cores

### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* Not as fast as it could be
* Not longer completely compatible with MySQL

### Used by : 
* BlaBlaCar
* Auto Europe
* Ansell Healthcare


## PostgreSQL: 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Highly expandable
* Possible to process complex data types
* Flexible full text search
* Creation of own functions, triggers, data types, etc

### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :

* Comparatively low reading speed
* No schema versioning


### Used by : 
* Apple
* Twitch
* Skype
* Instagram
* Spotify

## SQLite : 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Serverless : simple to setup and no configuration needed
* File-based system so it is very portable



### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* No network Access
* Not for large-scale applications
* No user management


### Used by : 
* Apple
* Adobe
* Airbus
* DropBox
* Bosch

## MySQL: 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* More investment and innovation in MySQL than ever
* On-demand Scalability
* MySQL is designed with focus on Web
* Most used open source DB
* High performance
* Data security
* Complete workflow control


### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* Not as mature as other relational databases management systems
* Oracle-owned instead of community driven
* Big names are migrating to others databases



### Used by : 
* Uber
* Airbnb
* Netflix
* Shopify
* Amazon
* Twitter


# Our technological choice for the frontend :

We chose MySQL because it is the most used DB system at the moment, because it is easily scalable on-demand, it is designed for the Web developping and it is also high performing. To sum up it fills up all our needs for this project and it is the most adapted for it due to the great documentation about it and its data security.
The reason we didn't chose MongoDB is because we wanted a relational database and MongoDB doesn't work that way.<br>
We also could use MariaDB but even thought it is a fork of MySQL, the documentation for MySQL and the support of it was still better for our application.