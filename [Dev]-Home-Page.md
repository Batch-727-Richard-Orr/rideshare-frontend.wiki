# Home Page Explained
This page is comprised of 3 major components: home-page, login, and sign-up-modal.

### home-page
This is just an html page that also holds the login and sign-up-modal components.

### login
This component houses the text of the Log In button itself, the modal that shows up when clicked, and the code necessary to log in as a user.

The `login()` function is the only one actually used. The rest seems to be legacy code from a previous version of the project. Logging in consists of checking the server for the username that the user inputs and then storing the user's id, name, and work/home address in `sessionStorage`. No passwords are stored or used. The page will redirect to the Drivers page when successful.

## sign-up-modal
Like the login component, this houses the text of the button, the modal that shows up when clicked, and the code necessary to register a new user.

The `submitUser()` function is the main function for this component. It will send the user object created from the form input to the server and get back a fake user object that will either have all fields undefined (which means registration was successful) or a field will contain an error string which is used for form validation. 

The `UserService` is what's actually sending and receiving the User object and to get all users for username validation. The `BatchService` is used to populate the Batch select options. The `BsModalService` handles showing and hiding modal. The `GoogleService` and `LocationService` are used by the autocomplete input field to validate the address on the frontend using Google Maps API Places library.