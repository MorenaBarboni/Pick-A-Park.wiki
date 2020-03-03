# System Architecture

The following components diagram shows the architecture of the system.

<p align="center">
<img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/ComponentsDiagram.jpg">
</p>  <br/>


The system foresees the presence of a NodeJS server, a MongoDB database and three type of clients that can interact with the services exposed by the server through means of RESTful APIs. The clients interact both with the Pick-A-Park API service, and with third-party services.

### [[Android Application|Mobile Application]]
The Android application can be used by the drivers to book parkings, access the navigation functionality, and perform other operations. The main components of the application are:
* **Views**: A view, or a layout, is used to design the user interface.
* **Activities**: activities are java classes that define the logic of the application.
* **Volley library**: The volley library is used to execute http requests and handle responses. It allows the application to interact with the REST services exposed by the server.

The mobile application interacts with multiple services:
* **Pick-A-Park API**: to manage user data and the relative resources;
* **Google API**: to perform operations such as Geocoding and retrieving Directions.

### [[Parking Spot|Parking Spot]]
The second type of client is represented by the parking spot device. In fact, each parking spot will be equipped with a controller board that will be connected to an IR sensor and a camera to monitor the activity of the vehicles that use the parking space. The device will interact with the following services:
* **Pick-A-Park API**: to monitor the status of each parking spot, and register the activity of the drivers.
* **OpenALPR API**: to perform license plate recognition.


### [[Web Application|Web Application]] 

**Client :** The AngularJS client implements the management side of the system. The application can be used by the municipality, the parking companies and the municipal police to carry out various operations regarding the management of parkings. The main components of the web application client are:
* **Views**: presents information to the user;
* **Controllers**: contains the control logic. One controller has been defined for each private area.
* **Services**: AngularJS services are objects that allow us to share code across the application. Services can be injected into controllers as dependencies in a modular way. In our case, each service provides access to REST services by defining http requests, and returns the response to the controller. 

**Web Server :** The NodeJS server handles client requests and responses for multiple concurrent clients. 
ExpressJs is a  lightweight server framework that extends NodeJS features to easily implement REST APIs.
The Mongoose module is a MongoDB object modeling library that allows us to define database schemas. Mongoose relies on the MongoDB Node.js Driver to talk to MongoDB.
 
**Database :** MongoDB provides the data storage functionality for our system. MongoDB is a document oriented database, which means that it stores data in the form of JSON-like documents. More specifically, the server interacts with MongoDB Atlas, a MongoDB cloud database service. 



