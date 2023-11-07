## AT 1, User Story 5: User Registration and Login

### Test Case 1: Successful User Registration

* Given the user is on the registration page,
* When the user selects their user role as "buyer" and provides a valid email and a strong password meeting security criteria,
* And clicks the "Create Account" button,
* Then the system should display a confirmation message "Your account has been created successfully."
* And the user should receive a confirmation email.

### Test Case 2: Successful User Login

* Given a registered user is on the login page,
* When the user enters their valid email and password,
* And clicks the "Login" button,
* Then the system should redirect the user to their respective dashboard based on their role (buyer, broker, or admin).

## AT 2, User Story 5: User Role Selection and Admin Privileged Account

### Test Case 1: User Role Selection During Registration

* Given the user is on the registration page,
* When the user selects their user role as "admin" during registration,
* Then the system should allow the user to complete the registration process successfully.

### Test Case 2: Admin Privileged Account Access

* Given an admin user is on the login page,
* When the user enters their valid admin credentials (email and password),
* And clicks the "Login" button,
* Then the system should redirect the user to a dashboard with admin privileges, displaying additional administrative features or tools that are not available to regular users.

## AT 1, User Story 6: Broker Search by City and Province

### Test Case 1: Successful Broker Search by City

* Given the user is on the broker search page,
* When the user enters a valid city name in the search input field,
* And selects a province from the dropdown menu,
* And clicks the "Search" button,
* Then the system should display a list of brokers located in the specified city and province.

### Test Case 2: No Brokers Found for Search Criteria

* Given the user is on the broker search page,
* When the user enters a city name and province that do not match any brokers in the system,
* And clicks the "Search" button,
* Then the system should display a message indicating that no brokers match the search criteria.

## AT 2, User Story 6: Displaying Broker Contact Details

### Test Case 1: Display Broker Contact Details

* Given the user has conducted a successful broker search,
* When the user selects a broker from the search results,
* Then the system should display the contact details of the selected broker, including their name, phone number, email address, and any additional contact information.

### Test Case 2: Contacting a Broker

* Given the user has accessed a broker's contact details,
* When the user clicks on the email address or phone number of the broker,
* Then the system should initiate the user's email client and allow the user to easily contact the broker.

## AT 1, User Story 7: Submitting an Offer

### Test Case 1: Successful Offer Submission

* Given the user is on a property listing page,
* And the "Submit an Offer" button is available,
* When the user clicks on the "Submit an Offer" button,
* And completes the offer submission form with valid details, including offer price, proposed closing date, and any additional information,
* And clicks the "Submit Offer" button,
* Then the system should display a confirmation message "Your offer has been submitted successfully."
* And the broker associated with the property should receive an email notification containing details of the submitted offer.

### Test Case 2: Unsuccessful Offer Submission (Validation Error)

* Given the user is on a property listing page,
* And the "Submit an Offer" button is available,
* When the user clicks on the "Submit an Offer" button,
* And attempts to submit the offer form with invalid or missing information,
* And clicks the "Submit Offer" button,
* Then the system should display error messages next to the relevant form fields, indicating the validation issues.

## AT 2, User Story 7: Viewing Offer Status

### Test Case 1: Viewing Pending Offer Status

* Given the user has submitted an offer that is still pending,
* When the user navigates to the "My Offers" section of their account,
* Then the system should display the pending status for the submitted offer.

### Test Case 2: Viewing Accepted Offer Status

* Given the user has submitted an offer that has been accepted,
* When the user navigates to the "My Offers" section of their account,
* Then the system should display the accepted status for the submitted offer.

### Test Case 3: Viewing Rejected Offer Status

* Given the user has submitted an offer that has been rejected,
* When the user navigates to the "My Offers" section of their account,
* Then the system should display the rejected status for the submitted offer.

