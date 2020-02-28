The pick a park project comes with built in REST API that offer a simple interface to the different types of users and devices.

## Description

The following sequence diagram represent a high-level request and response data flow of our MEAN stack application. The client-side consists of the web application AngularJs client. However, this can be replaced by the mobile Android client or the parking spot device. In that case, the client would directly send RESTful API requests to the NodeJs server.

<br/>
<p align="center">
<img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/APIsequence.jpg">
</p>
<br/>

<p>
The next sequence diagram represents a request and response flow for a specific request.

A parking company employee accesses the management web page, and the controller initializes itself,  triggering a function to retrieve all the parking spots managed by the company. Then the controller calls the service function `parkingComp.getParkings(user.company)`. Services expose functionalities to the controllers and increase modularity and reusability in our application. When the function is called, the corresponding RESTful api request is triggered. The NodeJs server handles the API request and response. The server handles these requests in an asynchronous and non-blocking way. When the query data has been retrieved, the callback function is invoked and the json response is returned to the client. </p>

<br/>
<p align="center">
<img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/APIsequence2.jpg">
</p>
<br/>


## Methods

### [[Drivers|Drivers API]]
* POST _/driver-login_ - Driver login
* POST _/driver_ - Driver registration

### [[Web App users|Users API]]
* GET _/users_ - Retrieve web app user data
* POST _/login_ - Web app user login
* POST _/users_ - Web app user registration

### [[Companies|Companies API]]
* GET _/companies_ - Retrieve all companies data
* GET _/companies:name_ - Retrieve specific company data
* POST _/companies_ - Create a new company
* DELETE _/companies_ - Delete a company

### [[Parkings|Parkings API]]
* GET _/companies/:name/parkings_ - Retrieve all the parking spots of a parking company
* GET _/companies/:name/parkings/:id_ - Retrieve a specific parking spot of a parking company
* POST _/companies/:name/parkings_ - Create a new parking spot
* DELETE _/companies/:name/parkings/:id_ - Delete a parking spot
* PATCH _/companies/:name/parkings/:id_ - Update properties of a parking spot

### [[Bookings|Bookings API]]
* POST _/companies/:name/bookings_ - Create a new booking for a parking spot

### [[Stops|Stops API]]
* GET _/stops_ - Retrieve all the stops
* PATCH _/stops/:id_ - Update properties of a stop

### [[Stops simulation|Stops API]]
* POST _/stops/start_ - Simulate driver arrival 
* PATCH _/stops/end_ - Simulate driver departure

### [[Destination|Destinations API]]
* GET _/destination_ - Retrieve a parking according to the driver's destination

### [[Notices|Notices API]]
* POST _/notices_ - Creates a new notice


