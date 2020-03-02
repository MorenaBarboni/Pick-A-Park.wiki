## Overview
<p>
The Android application has been designed to have many functionalities, such as managing payments, vehicles and stops for the driver. However, its core functionalities consist in the parking booking and the navigation. These allow a driver to search for a parking spot near its final destination and place a reservation. Then the application directs the driver towards the parking spot.
</p>

<p>
The application interacts with the Pick-A-Park API services to perform user authentication, and to manage payments and bookings. However, <b>Google APIs</b> are also used to implement an efficient navigation functionality. These are:
<ul>
  <li> <b>Geocoding:</b> The Geocoding API service allows to convert the address input by the user into geographic coordinates (latitude and longitude). The data can then be sent to the central server to retrieve the closest parking with more precision. </li>
  <li><b>Directions:</b> The Google Directions API service allows to calculate directions between locations. It is possible to search for directions specifically for driving. Once specified the origin and the destination (in form of a string, or as coordinates), it is possible to obtain the most efficient routes between the two locations.  This allows the application to direct the driver towards the parking spot in the most efficient way, as the API takes into account travel time, distance and other factors to pick the best route. </li>
</ul>

All the HTTP requests are handled by means of the <b>Volley</b> library.
</p>

## Architecture

The following schema shows the general architecture of the Android application.

<img src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/architecture.png">

## Activities

<br/>
<table style="width:100%">
  <tr>
    <th>MainActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen9.png"></td>
    <td>This is the screen shown after installing the application on your device. At this point, the user can choose whether to: <br/>
<ul>
  <li>Log in to the application clicking the button on the left;</li>
  <li>Register himself clicking in the “Sign In” button; </li>
</ul>
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th>RegistrationActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen0.png"></td>
    <td>In this activity a user can register as a driver:
<ul>
  <li>"Name" and "Surname" fields cannot be empty;</li>
  <li>"email" and "telephone number" fields cannot be empty and must be consistent (e.g. email@mail.com and 555 555)</li>
  <li>“password” should be composed by  at least 8 character
</li>
</ul>
By clicking the "sign in" button the data entered by the user is sent to the server in POST to be validated and subsequently added to the database, if there are no problems the user is redirected to homeActivity and the data is saved in the server.
</td>
  </tr>
</table>


<br/>
<table style="width:100%">
  <tr>
    <th>LogInActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen1.png"></td>
    <td>
In this activity a user can log in as a driver with:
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
    <th>HomeActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen3.png"></td>
    <td>
In this activity a driver can access to the application functionalities: <br/>
<ul>
  <li>By clicking on the <b>FIND A PARK</b> button the driver has access to the main function of the application, that is to find and book a parking space near the destination;</li>
  <li>By clicking on the <b>DETAILS</b> button the user can view and modify his data, for example add his vehicles and payment methods;</li>
<li>By clicking on the <b>PAYMENT</b> button the user can view and manage all pending or executed payments;</li>
<li>By clicking on the <b>NOTICE</b> button the user can see if there are notices (for example problems with payments or notices of fine);</li>
<li>By clicking on the <b>SETTINGS</b> button the user can manage preferences;</li>
<li>
by clicking the <b>LOG OUT</b> button the user can log out from the application and return to the MainActivity.</li>
</ul>

</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th>StartAndDestinationActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen4.png"></td>
    <td>
By clicking on the “FIND A PARK” button the driver arrives to this activity. At this point the driver must insert two addresses:
<ul>
  <li>The start address;</li>
  <li>The address of the destination</li>
</li>
</ul>

Once the user clicks on the confirm button, the Geocoding API are called: those API allows to convert the address input by the user into geographic coordinates ( latitude and longitude).
Geographic coordinates will be then used to retrieve the directions. The user is then redirected to the FindAParkSelectionActivity activity 
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th>FindAParkSelectionActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen5.png"></td>
    <td>

In this activity the user can choose which vehicle and payment method to use, and his preferences for the parking spot.

Once it is done, the user can click on “Find your park”. A GET request is sent to the server to obtain the parking closest to the previously specified user destination. If a parking is available, the user is redirected to the BookingConfirmationActivity activity.
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th>BookingConfirmationActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td><img min-height="500px" max-height="450px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen6.png"></td>
    <td>
In this activity the parking details are shown and the user can confirm the reservation and have the necessary information to get to the parking.
If there were no problems with the booking, the user is redirected to the activity MapActivity.
</td>
  </tr>
</table>

<br/>
<table style="width:100%">
  <tr>
    <th>MapActivity</th>
  <th>Description</th>
  </tr>
  <tr>
    <td>
<div class="row">
<img width="800px" src="https://github.com/MorenaBarboni/Pick-A-Park/wiki/Images/screen10.png">
</div>
</td>
    <td>
In this activity the user is guided to the parking spot reserved for him.
Pressing the "Start" button starts the route to the parking space, and the "Start" button is replaced by a "Cancel" button that returns to HomeActivity. <br/><br/>

At the beginning the <i>CloserPark</i> button is disabled. Every 5 seconds the same GET request carried out in FindAParkSelectionActivity is sent to the server. If a parking space closer to the current destination is found, then the button is enabled and the user is able to press it. If the user presses the button he is redirected to the BookingConfirmationActivity where he can confirm the reservation for his new parking and obtain the necessary indications.
<br/><br/>
PLEASE NOTE: the application is under development so the route is represented by an animation.
</td>
  </tr>
</table>



