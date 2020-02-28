
## Overview
The third type of client is defined by the microcontroller that will be installed in correspondence of each parking spot.

The system will be able to communicate with the server through the RESTful service in order to register the data concerning the activity of the vehicles, and to update the status of the parking spot in real-time.
Moreover, it will communicate with the OpenALPR service to perform vehicle recognition operations.
The **OpenALPR** Cloud API is a web service that analyzes images of vehicles and responds with detailed information, including the license plate. 

The system will work as follows:

* When a car first arrives, it is identified through OpenALPR;
* Then another API call is triggered according to the action performed by the driver (arrival or departure).

## Architecture

The parking spot device will be equipped with the following sensors and modules:

* **Active IR sensor**: An IR sensor will be placed at the entrance of the parking spot. This makes it possible to detect whenever a car is entering or leaving the parking spot.

* **Camera**: A camera will be placed at the front of the parking spot. When it is triggered by the presence of a vehicle, it will take a picture. The camera will be equipped with night vision in order to allow the recognition service to return the plate number even in low light conditions.

* **Wi-Fi module**: The device will be equipped with a Wi-Fi module in order to allow communication with the servers.

The detection process will work as follows:

When a vehicle first arrives at the parking spot, the IR sensor detects motion, and the camera takes a photo. The controller will send a request to the OpenALPR service containing the picture of the car to be identified. Then, the OpenALPR API returns the car details containing the plate number. <br/><br/>


<p align="center">
<img align="center" width="900px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/parkingArrival.jpg">
</p> <br/><br/>


At this point, the controller sends a new request to the server containing the license plate number and the details of the parking spot. This triggers the creation of a new stop document in the database. <br/><br/>

<p align="center">
<img align="center" width="900px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/parkingDeparture.jpg">
</p> <br/><br/>

When the vehicle leaves the parking spot, the IR sensor detects the motion and the controller sends a new request to the server. This request updates the stop document created during the arrival of the vehicle.

So each parking spot will be able to detect the arrival and the departure of a vehicle. These events trigger two API calls to the server, to create and update a stop document respectively. We defined two APIs to simulate these two scenarios:

* **Stop start**: The API takes as an input the ID of the parking spot, the name of the parking company and the license plate read by the sensor. The server side logic creates a new stop document from the received data, applies a timestamp to the stop, and checks if there is an active booking for the plate number read by the sensor. If there is no booking, the stop is registered as invalid. <br/><br/>

[[/Images/sequenceArrival.jpg|Sequence Arrival]]
<br/><br/>


* **Stop end**: When the driver leaves the parking spot, the relative stop document is updated. A departure timestamp is added to the document, and the total cost of the stop is calculated.<br/><br/>

[[/Images/sequenceDeparture.jpg|Sequence Departure]]




