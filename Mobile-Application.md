## Overview
<p>
The Android application has been designed to have many functionalities, such as managing payments, vehicles and stops for the driver. However, its core functionalities consist in the parking booking and the navigation. These allow a driver to search for a parking spot near its final destination and place a reservation. Then the application directs the driver towards the parking spot.
</p>

<p>
The application interacts with the <b>Pick-A-Park API</b> services to perform user authentication, and to manage payments and bookings. However, <b>Google APIs</b> are also used to implement an efficient navigation functionality. These are:
<ul>
  <li> <b>Geocoding:</b> The Geocoding API service allows to convert the address input by the user into geographic coordinates (latitude and longitude). The data can then be sent to the central server to retrieve the closest parking with more precision. </li>
  <li><b>Directions:</b> The Google Directions API service allows to calculate directions between locations. It is possible to search for directions specifically for driving. Once specified the origin and the destination (in form of a string, or as coordinates), it is possible to obtain the most efficient routes between the two locations.  This allows the application to direct the driver towards the parking spot in the most efficient way, as the API takes into account travel time, distance and other factors to pick the best route. </li>
</ul>

All the HTTP requests are handled by means of the <b>Volley</b> library.
</p>

## Architecture

The following schema shows the general architecture of the Android application.

<img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/architecture.png">
<br/>


## Activities

<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>MainActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-main.png"></td>
    <td>This is the screen shown after installing the application on your device. At this point, the user can choose whether to: <br/> <br/>

<ul>
  <li><b>Log in</b> to the application clicking the button on the left;</li>
  <li><b>Register</b> himself clicking in the “Sign In” button; </li>
</ul>
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>RegistrationActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-registration.png"></td>
    <td>In this activity a user can register as a driver: <br/><br/>
<ul>
  <li>"Name" and "Surname" fields cannot be empty;</li>
  <li>"email" and "telephone number" fields cannot be empty and must be consistent (e.g. email@mail.com and 555 555)</li>
  <li>“password” should be composed by  at least 8 character
</li>
</ul>
By clicking the "sign in" button the data entered by the user is sent to the server in POST to be validated and subsequently added to the database, if there are no problems the user is redirected to <i>homeActivity</i> and the data is saved in the server.
</td>
  </tr>
</table>


<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>LogInActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-login.png"></td>
    <td>
In this activity a user can log in as a driver with:  <br/><br/>
<ul>
  <li>His phone number;</li>
  <li>His password</li>
</li>
</ul>
By clicking the "log in" button the data entered by the user is sent to the server in POST to be validated, if there are no problems the user is redirected to homeActivity.
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>HomeActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-home.png"></td>
    <td>
In this activity a driver can access to the application functionalities:  <br/><br/>
<ul>
  <li>By clicking on the <b>FIND A PARK</b> button the driver has access to the main function of the application, that is to find and book a parking space near the destination;</li>
  <li>By clicking on the <b>DETAILS</b> button the user can view and modify his data, for example add his vehicles and payment methods;</li>
<li>By clicking on the <b>PAYMENT</b> button the user can view and manage all pending or executed payments;</li>
<li>By clicking on the <b>NOTICE</b> button the user can see if there are notices (for example problems with payments or notices of fine);</li>
<li>By clicking on the <b>SETTINGS</b> button the user can manage preferences;</li>
<li>
By clicking the <b>LOG OUT</b> button the user can log out from the application and return to the MainActivity.</li>
</ul>
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>StartAndDestinationActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-parkStartDestination.png"></td>
    <td>
By clicking on the “FIND A PARK” button the driver arrives to this activity. At this point the driver must insert two addresses:  <br/><br/>
<ul>
  <li>The start address;</li>
  <li>The address of the destination</li>
</li>
</ul>

Once the user clicks on the confirm button, the Geocoding API are called: those API allows to convert the address input by the user into geographic coordinates ( latitude and longitude).
Geographic coordinates will be then used to retrieve the directions. <br/>
The user is then redirected to the <i>FindAParkSelectionActivity</i> activity 
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>FindAParkSelectionActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-parkDetails.png"></td>
    <td>

In this activity the user can choose which vehicle and payment method to use, and his preferences for the parking spot.

Once it is done, the user can click on “Find your park”. <br/>
A GET request is sent to the server to obtain the parking closest to the previously specified user destination. If a parking is available, the user is redirected to the <i>BookingConfirmationActivity</i>.
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 35%>BookingConfirmationActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 35%><img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-booking.png"></td>
    <td>
In this activity the parking details are shown and the user can confirm the reservation and get the necessary information to reach the parking spot.
If there were no problems with the booking, the user is redirected to <i>MapActivity</i>.
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 45%>MapActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td width = 45%>
<img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen-maps.png">
</div>
</td>
    <td>
In this activity the user is guided to the parking spot reserved for him.
Pressing the "Start" button starts the route to the parking space, and the "Start" button is replaced by a "Cancel" button that returns to <i>HomeActivity. <br/><br/>

At the beginning the <i>CloserPark</i> button is disabled. Every 5 seconds the same GET request carried out in FindAParkSelectionActivity is sent to the server. If a parking space closer to the current destination is found, then the button is enabled and the user is able to press it. If the user presses the button he is redirected to the BookingConfirmationActivity where he can confirm the reservation for his new parking and obtain the necessary indications.
<br/><br/>
PLEASE NOTE: the application is under development so the route is represented by an animation.
</td>
  </tr>
</table>
<br/>

In order to better show how the mobile application interacts with the server and the third-party services, we report the following sequence diagram. The diagram shows the flow of requests and responses during the parking spot research, booking and navigation stages.
<br/><br/>

<p align="center">
<img align="center" width="700px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/SequenceApp.png">
</p>


## Future Developments

<br/>
<table style="width:100%">
  <tr>
    <th width = 30%>FindAPark</th>
  <th>Description</th>
  </tr>
  <tr >
    <td width = 30%><img  src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/iconset1.png"></td>
    <td>

<i>Current state</i>: 
simulates driving a driver through an animation without actual localization

<i>Future developments</i>: 
<ul>
  <li>The button will be disabled until the user has provided at least one car and a payment method.If the button is disabled the icon on the left will be replaced with the one on the right;</li>
  <li>Apply a real location of the user with an actual tracking on a map</li>
</li>
</ul>
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 30%>Notice</th>
  <th>Description</th>
  </tr>
  <tr >
    <td width = 30%><img  src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/iconset2.png"></td>
    <td>

<i>Current state</i>: 
Not implemented

<i>Future developments</i>: 
<ul>
  <li>This part of the application is dedicated to notices. If the user has overdue payments, the parking company may want to warn the user before proceeding legally;</li>
  <li>This activity will show a table with all the notices for the current user;</li>
<li>When a user has at least one notification, the icon on the left will be replaced with the one on the right.
</li>
</ul>
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 30%>Details</th>
  <th>Description</th>
  </tr>
  <tr >
    <td width = 30%><img  src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/details.png"></td>
    <td>

<i>Current state</i>: 
Not implemented

<i>Future developments</i>: 
<ul>
  <li>In this part of the application the user can update / modify / add personal details and information;</li>
  <li>In order to search for and reserve a parking space, the user must add one or more payment methods and one or more cars in this section.
</li>
</ul>
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th width = 30%>Payments</th>
  <th>Description</th>
  </tr>
  <tr >
    <td width = 30%><img  src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/payment.png"></td>
    <td>

<i>Current state</i>: 
Not implemented

<i>Future developments</i>: 
This part should be divided into two subsections:
<ul>
  <li>A first section to access the history of payments;</li>
  <li>Another section with the list of payments to be made. They user should also be able to select from the list the payments he wants to make.</li>
<li>It might be a good idea to include an option for enabling automated payment (for example, every week all the user stops are automatically paid)</li>
</ul>
</td>
  </tr>
</table>
