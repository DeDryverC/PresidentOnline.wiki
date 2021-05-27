### Project architecture

![](http://image.noelshack.com/fichiers/2021/21/4/1622123631-image-2021-05-27-155351.png)

### How it works
#### Frontend <br/>
Our frontend is working in React JS, using one file per page. Every dynamic information displayed on the screen will be fetched by our backend and sent to frontend with websockets
#### Backend <br/>
Our backend will first fetch data from the database using the routes, which will use the controllers to access the models, finally querying the database for the needed data. After receiving the fetched data the backend sends it to the frontend by using web sockets. <br/>
The socket connections with the frontend will be done in server.js and will use several ports (5001, 5002, 5003, etc...) . 

### Deployment
1. **Web Hosting :** The website is hosted on Netlify. It provides a free hosting for our React/NodeJs application based on the GitHub. It also provides us free https certificate.
More information on [this page](https://github.com/DeDryverC/PresidentOnline/wiki/Security)

2. **Database Hosting :** The MySQL database is hosted on one of our VPS provided by the EPHEC. It allows us to have full control on it everytime we want.