# Comparison of Backend technology choices : 
## NodeJS : 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Fast
* Use Javascript language
* Asynchronous I/O : can do multiple operations at the same time
* Wide documentation
* Support API Rest easily
* Javascript Unit Testing framework like Jasmin Framework 


### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* Not effective with large scale applications
* Can slow application if it make high CPU tasks


### Used by : 
* Linkedin
* Uber
* PayPal
* Ebay


## Django : 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Using Python
* Powerfull and fast
* Made by web-dev and for web-dev ( resolve al lot of problems )
* Large documentation
* Architechture is done

### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* Useless for small projects
* Everything in a single file
* Knowledge of full system is required to work

### Used by : 
* Netflix
* Amazon Prime ( streaming )
* Instagram


## Flask : 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Easy to understand, the best for beginners
* Unit testing in integrated support
* Flexible ( everything can be changed, different than Django)


### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :

* Use modules ( bad for security if a malicious module is included )
* Can't afford multiple requests without a longer time


### Used by : 
* Reddit
* Airbnb
* Mozilla

## Symfony : 

### ![+](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626958919.png) **Advantages** : 
* Librairies easy to install and easy to use
* Documentation well written


### ![-](https://nsa40.casimages.com/img/2021/04/06/mini_210406041626900970.png) **Disadvantages** :
* Not a lot of answers about problems
* Small community

### Used by : 
* Trivago
* BlablaCar


# Our technological choice for the frontend :

We choose NodeJS because for three main reasons:
1. NodeJS can handle large amount of connections at the same time and it is very important because the game will require a lot of accesses
2. Having a JS backend allows us to work with socket.io, which we need for our website
3. NodeJS works well for rest API's
