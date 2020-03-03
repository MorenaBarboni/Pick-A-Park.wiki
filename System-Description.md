## Overview
The Pick-a-Park system has been created to solve the problem of reducing the time to find a parking space when driving through the city. <br/>
To this end, the system has been designed to include four main components: A web application for the institutions and the parking companies, a mobile application for the drivers, and a parking spot IoT device. A main server will provide RESTful APIs in order to interact with the clients.

The following actors have been identified:

| Name| Description| 
| ------------- | ------------- |
| Driver| It makes use of the parking spaces | 
| Municipality employee| It approves the construction of new parking spaces in the city. It is also responsible for the usability of the parking spaces| 
| Parking company employee | It is responsible for a set of parking spaces approved by the municipality. It can decide the properties of a parking space such as the hourly rate | 
| Municipal police employee | It is responsible for checking the validity of the driver stops | 


The **web application** will be accessible by the municipality employees, the parking company employees and the police officers. This represents the frontend of our software management system that will allow the users to manage different types of resources, such as the parking spots and the driver stops. Each type of user is able to access a personal area, from where different functionalities will be made available. 

The **mobile application** has been designed for the drivers. Its main objective is to allow a driver to input a destination, in order to retrieve the closest available parking space. The maximum distance from the parking space can be set by the user, that can decide if he wants to book the proposed result. In that case, the driver will be directed towards such destination. Even if the navigation is the core of the application, it will also  include additional functionalities such as management of vehicles, stops and payment methods.

Moreover, the system foresees the presence of an **IoT device** installed in correspondence of each parking spot.  The sensors will allow to determine if the space is free or busy, and an a third party service will be invoked to allow the recognition of the plate number of the vehicle.

## Objectives

The main goal of the project is to grant a useful service to the drivers who are looking for a parking space as near as possible to their final destination;
* The Android application will provide a **dynamic and continuous parking spot research** function to the drivers. In fact, the application will send requests to the server to check if a parking spot closer to the current one has become free.
   * In order to provide an accessible service, the research activity will be designed to find parking spots with specific characteristics. These include the possibility of searching for an indoor, outdoor and accessible parking, and to choose the maximum distance between the parking spot and the driver's destination.
* The application will also include a **booking functionality**. If a vehicle parks on a parking spot without a reservation, the stop will be considered invalid. 
* A **navigation** activity will also be included in the application to direct the user towards his destination, and to inform him about the current position and the distance from the parking spot.

The main goal of the web application is to provide management functionalities however, different objectives have been defined according to the specific actor considered.
* A **municipality employee** will be able to approve the parking space requests sent by the parking companies.
 Moreover, he will also be able to check the current status of each parking space and, if needed, decide to deactivate a parking space. This can be useful in many situation, such as road work in the area.
* Each **parking company employee** will have a private area from which it will be able to request new parking spaces to the municipality. The application will show the status of each parking spot in real-time, and will show useful insights about the usage of each parking spot. The companies will also be able to check problematic stops, such as the ones that have not been paid by the drivers, and invalid stops. These problems can be notified to the municipal police through a notification system.
* A **municipal police employee** will be able to access the platform to check for notifications and issues sent by the parking companies, and proceed to remove the vehicle or impose a sanction.

An IoT device will be installed on each parking spot. The device will be equipped with sensors to determine and update the status of the parking spot, and it will be able to communicate the information to the server through an embedded antenna. This will also allow the management system to register the activity of the drivers, and to make the information available to the web application users.

## Project Benefits and Innovations

The Pick-a-Park project is based on the concept of a Smart City, an ideology that aims to realise technologies that improves services, infrastructures and quality of life. The main benefits of this project are strictly tied to the definition of a parking infrastructure that allows drivers to easily reach a parking space close to their destination.

We summarize some of the most important benefits introduced by the implementation of the system:

* **Less time spent searching for a parking space**: First of all, the time spent by a driver looking for a parking space can be significantly reduced. Being able to quickly find a parking space means less transit time on the road. This is useful for the drivers because they will be able to find and book a parking space, wasting less time pointlessly driving around the city.

* **Less pollution**: However it is also beneficial for the environment, as less traffic means less pollution, especially in the big cities where this problem is very critic.

* **Support for accessible parkings**: It is possible to search for parkings that present specific characteristics. For instance, it is possible to search for indoor, outdoor and accessible parkings, and to decrease the maximum distance between the parking and the final destination.

* **Analytics**: Both the Municipality and the parking companies will be able to access analitycs that will provide useful insights about the usage and the profits of each parking space. For instance, the municipality can determine the best period of the week to disable a parking space and carry out works in the area.

* **Stops management**: Parking companies will be able to check the payments and the status of each stop. For instance, it is possible to determine if a driver is using a parking spot whitout a valid prenotation, or if he's using a parking spot that had been booked by someone else. It is also possible to check if the user is late with the payment. Eventual problems can be notified to the municipal police through a notification system.
