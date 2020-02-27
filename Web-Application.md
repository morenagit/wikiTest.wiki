# Web Application

## General description
The web application side has been developed through the Mean stack architecture. MEAN is an open-source stack of Javascript-based technologies for building web applications. These technologies support the MVC (Model View Controller) architectural pattern. MEAN is an acronym for the four main technologies (from client-side, to server-side, to database) of the stack. These are:

* **M = MongoDB** is a document-oriented database that implements a NoSQL structure. MongoDB is also available as MongoDB Atlas, a fully managed cloud database.
* **E = Express.js** is a framework that supports and is used to host Node.js projects. It provides various features such as defining routes based on HTTP methods, and creating a REST API server.
* **A = Angular.js** is a client-side framework for building web apps based on the model–view–controller (MVC) architecture.
* **N = Node.js** is a runtime environment which runs server-side web applications.

The typical flow of request and responses in a MEAN stack web application takes place as follows:&nbsp;

[[/Images/MeanArchitecture.jpg|MEAN Architecture]]

* The client makes a request, which is processed by AngularJS.
* The request is forwarded to the NodeJS server.
* ExpressJS makes the request to the database.
* MongoDB processes the request, and returns the data to ExpressJS.
* ExpressJS sends a response to NodeJS.
* AngularJS receives the response from the server-side, and displays the result to the user.

