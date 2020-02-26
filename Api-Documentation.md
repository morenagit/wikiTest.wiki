# Api Documentation

The pick a park project comes with built in REST API that offer a simple interface to the different types of users and devices.

## Methods

### Drivers
* POST /driver-login - Driver login
* POST /driver - Driver registration

### Web App users
* GET /users - Retrieve web app user data
* POST /login - Web app user login
* POST /users - Web app user registration

### Companies
* GET /companies - Retrieve all companies data
* GET /companies:name - Retrieve specific company data
* POST /companies - Create a new company
* DELETE /companies - Delete a new company

### [[Parkings|API Parkings]]
* GET /companies/:name/parkings - Retrieve all the parking spots of a parking company
* GET /companies/:name/parkings/:id - Retrieve a specific parking spot of a parking company
* POST /companies/:name/parkings - Create a new parking spot
* DELETE /companies/:name/parkings/:id - Delete a parking spot
* PATCH /companies/:name/parkings/:id - Updates properties of a parking spot

### Bookings
* POST /companies/:name/bookings - Create a new booking for a parking spot

### Stops
* GET /stops - Retrieve all the stops
* PATCH /stops/:id - Updates properties of a stop

### Stops simulation
* POST /stops/start - Simulates driver arrival 
* PATCH /stops/end - Simulates driver departure

### Destination
* GET /destination - Retrieves a parking according to the driver's destination

### Notices
* POST /notices - Creates a new notice


