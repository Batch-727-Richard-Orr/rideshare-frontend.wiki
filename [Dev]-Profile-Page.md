This page is comprised of 5 major components: profile, profile-car, profile-contact, profile-location, and profile-membership

## profile
This is just an HTML page that houses the other four components and the buttons that trigger them to appear.

## profile-car
This component handles both the creation and updating of a user's car information. On initialization, it gets the car information of the currently logged in user and if one doesn't exist, the `updatesCarInfo()` function will use the `createCar()` function from the `carService` instead of its `updateCarInfo()` function. Both send a car object to the server and receive one back but the `updateCarinfo()` function will do error handling with that object.

## profile-contact
This component simply updates the contact information given when registering. Validation is handled by sending a User object to the server and receiving one back with error messages in the invalid fields.

## profile-location
This component makes use of the Google Maps API's Places library through the `googleService` to validate addresses by auto-completing them. Most of the logic behind how the auto-complete input field works is in the `locationService`. Otherwise, we just send an updated user object to the server and receive back one with error messages in the invalid fields.

## profile-membership
