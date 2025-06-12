# Instant Mobility Platform

## Summary

A platform that bundles mobility offers from various providers, enabling users to search, book, and pay for vehicles directly.

Key Features:

- User and provider account management.
- Vehicle registration, management, and booking.
- Payment processing and user reviews.
- Microservice architecture using Java/Kotlin and Spring.

## Functionality

### Functional requirements

| Unique Identifier | Name                      | Description                                                                                             | Priority | Actors/Roles     |
|-------------------|---------------------------|---------------------------------------------------------------------------------------------------------|----------|------------------|
| FR-01             | Vehicle Registration      | Providers can register vehicles for rental on the platform.                                             | High     | Providers        |
| FR-02             | Vehicle Management        | Providers can view, edit, and delete their registered vehicles.                                         | High     | Providers        |
| FR-03             | Define Vehicle Details    | Providers can define vehicle types, pricing, and restrictions.                                          | Medium   | Providers        |
| FR-04             | Fleet Monitoring          | Providers can monitor fleet status including location and availability.                                 | High     | Providers        |
| FR-05             | Vehicle Search            | Users can search for available vehicles based on location and filters.                                  | High     | Users            |
| FR-06             | Booking Management        | Users can book vehicles and terminate vehicle usage.                                                    | High     | Users            |
| FR-07             | Payment Processing        | Users can make payments for vehicle usage.                                                              | High     | Users            |
| FR-08             | Booking History           | Users can view their past booking history.                                                              | Medium   | Users            |
| FR-09             | Account Management        | Users and Providers can register and manage their accounts on the platform.                             | High     | Users, Providers |
| FR-10             | Location Detection        | The platform can detect and use a user’s current location for vehicle searches.                         | High     | Users            |
| FR-11             | Advanced Search Filtering | Users can filter vehicles by criteria such as type, restrictions (e.g., age, max distance).             | Medium   | Users            |
| FR-12             | Billing Models            | Providers can define the billing model for each vehicle (e.g., per hour, per kilometer).                | Medium   | Providers        |
| FR-13             | Feedback System           | Users can rate vehicles and providers after usage.                                                      | Medium   | Users            |

## Bounded Contexts
### 1. User Management Context:
Handles authentication, registration, and account details for both users and providers.

Domain Concepts:
* Users Account Management
* Authentication
* Reset Password

#### Tactical Design for UserMicroservice:
![UserMicroservice_TacticalDesign](https://github.com/user-attachments/assets/9a981970-1369-4fe0-b855-b2928775d052)

### 2. Vehicle Management Context:
Responsible for providers managing their vehicle fleet.

Domain Concepts:
* Vehicle (e-scooter, bike, e-car, etc.)
* Vehicle Type
* Vehicle Status (booked, available, location)
* Vehicle Restrictions (age, max distance/time)
* Vehicle Pricing Model (per hour, per km)
* CRUD operations on vehicles

![](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/vehicleManagement-class-diagram-plantuml.png?raw=true)

### 3. Booking Context: 
Handles searching for vehicles, filtering, booking, and terminating use.

Domain Concepts:
* Booking
* Booking Status
* Search (by location, filters)
* Vehicle Availability
* Booking Rules (restrictions validation)
* Booking History

#### Booking Microservice UML Design

![Booking UML Diagram](https://github.com/anjk07/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/BookingUML.png?raw=true)


### 4. Payment Context: 

* **Entities**: Payment (unique id).
* **Value Objects**: BillingModel (immutable rate/unit, tied to payment).
* **Aggregates**: Payment (root) with BillingModel (part).
* **Services**: PaymentProcessingService (processes payments).
* **Repositories**: PaymentRepository (persists payments).
* **No Factories**: Payment creation is straightforward via the service.

_**Payment Context UML class diagram**_

![Payment_Context](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/paymentContext.png)

### 5. Rating & Feedback Context:
Allows users to provide feedback about bookings.

Domain Concepts:
* Rating
* Review
* Vehicle Feedback
* Provider Feedback

### Tactical Design:
![Rating](https://github.com/user-attachments/assets/2baebf32-32da-4040-a3ef-04b8b8aadb90)

### Event Storming, Domain Storytelling

![Domain Storytelling](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/lab4-task2.jpg?raw=true)

### Context Mapping

![context_map](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/context_mapping.png)

## Customer Use Case Scenarios

### Account Management
- Register a new account  
- Log in to the system  
- Manage and update user profile information  

### Vehicle Discovery
- Search for available vehicles by:
  - Location
  - Vehicle type
  - Availability
- View detailed information about individual vehicles  

### Booking
- Book a vehicle for a selected time period  
- End a booking (e.g., return vehicle or mark as completed)  
- View booking history and past trips  

### Payment
- Pre-pay for a selected booking duration (e.g., 5 minutes, 30 minutes, 1 hour)  
- Process payment securely through integrated gateway  

### Feedback
- Submit feedback for provider and individual vehicle

## Provider Use Case Scenarios

### Account Management
- Register as a provider  
- Log in to the system  
- Manage and update provider profile information  

### Fleet Management
- Create, read, update, and delete vehicles in the provider’s fleet  
- Update vehicle properties:
  - Vehicle type (e-scooter, bicycle, e-bike, e-car)
  - Vehicle ID
  - Pricing
  - Billing model (per hour, per kilometer)
  - Availability
  - Restrictions (maximum permitted driving time, maximum permitted number of kilometers within a booking, age restriction, maximum number of persons)

### Booking Management
- View bookings made for provider’s vehicles

### Customer Feedback
- View customer feedback related to provider’s vehicles or service

## API Endpoints for MVP Use Cases

### User Management

Handles registration and profile updates for both customers and providers.

#### POST /auth/register
Registers a new user (customer or provider).
- Body:  
  ```json
  {
    "email": "string",
    "password": "string",
    "name": "string",
    "role": "customer" | "provider"
  }
  ```

#### POST /auth/login
Logs in a user.
- Body:  
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- Returns:
  ```json
  {
    "userId": "string",
    "role": "customer" | "provider"
  }
  ```

#### GET /users/{userId}
Retrieves user profile information.

#### PUT /users/{userId}
Updates the current user's profile.
- Body:  
  ```json
  {
    "name": "string (optional)",
    "email": "string (optional)",
    "password": "string (optional)"
  }
  ```

#### DELETE /users/{userId}
Deletes a user account.

---

### Vehicle Management

Covers provider fleet management and customer vehicle discovery.

#### POST /vehicles
Adds a new vehicle to the provider’s fleet.
- Body:  
  ```json
  {
    "type": "e-scooter" | "bicycle" | "e-bike" | "e-car",
    "vendorVehicleId": "string",
    "location": "string",
    "price": number,
    "billingModel": "per_hour" | "per_kilometer",
    "available": true,
    "restrictions": {
      "maxDrivingTimeMinutes": number,
      "maxKilometers": number,
      "ageRestriction": number,
      "maxPersons": number
    }
  }
  ```

#### PUT /vehicles/{vehicleId}
Updates vehicle details.
- Body:  
  ```json
  {
    "type": "e-scooter" | "bicycle" | "e-bike" | "e-car" (optional),
    "vendorVehicleId": "string" (optional),
    "price": number (optional),
    "billingModel": "per_hour" | "per_kilometer" (optional),
    "available": true | false (optional),
    "restrictions": {
      "maxDrivingTimeMinutes": number (optional),
      "maxKilometers": number (optional),
      "ageRestriction": number (optional),
      "maxPersons": number (optional)
    }
  }
  ```

#### GET /vehicles
Returns all vehicle data. The front-end will provide sort and search functionality.

#### GET /vehicles/{vehicleId}
Returns detailed information about a specific vehicle.

#### DELETE /vehicles/{vehicleId}
Deletes a vehicle from the provider's fleet.

---

### Booking

Covers customer booking lifecycle and provider booking visibility.

#### POST /bookings
Creates a new booking for a vehicle.
- Body:  
  ```json
  {
    "vehicleId": "string",
    "durationMinutes": number,
    "active": true
  }
  ```

#### GET /bookings/{userId}
Lists bookings for a given user or provider.

#### PUT /bookings/{bookingId}/end
Ends a booking. (sets active to false)

#### DELETE /bookings/{bookingId}
Cancels or removes a booking.

---

### Payment

Handles pre-payment before a booking.

#### POST /payments
Processes a pre-payment for a booking.
- Body:  
  ```json
  {
    "bookingId": "string",
    "amount": number
  }
  ```
- Returns:
  ```json
  {
    "paymentId": "string",
    "status": "success"
  }
  ```

#### GET /payments/{bookingId}
Returns the status and details of a specific payment.

---

### Rating / Feedback

Allows customers to submit feedback and providers to view it.

#### POST /feedback
Submits feedback for a completed booking.
- Body:  
  ```json
  {
    "bookingId": "string",
    "customerId": "string",
    "vendorId": "string",
    "vehicleId": "string",
    "rating": number,
    "comment": "string"
  }
  ```

#### GET /feedback/vendorId
Gets feedback related to the provider’s vehicles or service.

---

## Architecture design

### Class diagram: 

![class_diagram](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/class%20diagram.png)

### Microservice Architecture:

- Overview of services: User Service, Provider Service, Vehicle Service, Booking Service, Payment Service.
- Component diagrams for service interactions.

### Deployment Diagram:

- Cloud-based deployment with load balancers, databases, and service instances.

### Technology Stack:

- Java/Kotlin with Spring Framework.
- PostgreSQL for the sample database.
- REST APIs for communication.


## Implementation

### Technologies

- **Spring Boot** – For building REST-based microservices efficiently with embedded Tomcat.
- **Spring MVC** – Used to expose RESTful endpoints and handle request routing.
- **Spring Cloud Eureka** – Service discovery allowing microservices to dynamically register and discover each other.
- **Spring Cloud Config** – Centralized configuration management for all microservices from a single remote Git repository.
- **PostgreSQL** – Each microservice uses its own PostgreSQL database schema to maintain data independence.
- **Postman** – Used for manual testing of REST APIs across all services during development.

### Solution architecture

Each bounded context has been implemented as an independent Spring Boot microservice. The services register themselves with **Eureka**, which acts as a centralized service discovery server. 

Microservices interact via **synchronous REST calls**. At this stage, direct integration between services is limited; mocked data is used where cross-service calls are planned.

A **Spring Cloud Config Server** is used to serve configuration properties (e.g., database URLs, ports, service names) from a centralized Git repository.

Example microservices:
- **UserService** – handles login and registration.
- **BookingService** – manages vehicle booking.
- **PaymentService** – handles payments related to bookings.
- **VehicleService** – registers and lists vehicles from providers.
- **FeedbackService** – enables rating of vehicles and providers.

Each service exposes its API via Spring MVC. Basic frontend forms or interfaces have been provided to test functionality, as required.


--------------------------------------------------------------------------------

## **For Providers**

### 1. Register and Manage Vehicles
- **Step 1**: Log in to the platform using your provider account.
- **Step 2**: Navigate to the "Vehicles" section.
- **Step 3**: Click "Register Vehicle" to add a new vehicle.
  - Fill in the vehicle details: type (e.g., e-scooter, bicycle), model, price, and billing model.
- **Step 4**: You can edit or delete a vehicle by selecting it from your vehicle list and making the necessary changes.
- **Step 5**: Repeat the process to register multiple vehicles.

### 2. Monitor Fleet Status
- **Step 1**: Go to the "Fleet Status" section.
- **Step 2**: View your vehicle list, including their locations and current availability (whether they are booked or vacant).
- **Step 3**: Get real-time updates on vehicle status, including location tracking and current bookings.

---

## **For Users**

### 1. Searching for Vehicles
- **Step 1**: Open the app and allow location access to see nearby vehicles.
- **Step 2**: Use the search filters to narrow down available vehicles based on type (e.g., e-scooter, bicycle) and other restrictions (e.g., age limit, number of passengers).
- **Step 3**: Browse through the list of available vehicles, and select one that suits your needs.

### 2. Booking a Vehicle
- **Step 1**: Once you find the desired vehicle, click "Book Now."
- **Step 2**: Confirm your booking details (e.g., rental duration, price).
- **Step 3**: Proceed with the booking and receive a confirmation.

### 3. Making Payments
- **Step 1**: After the vehicle usage is complete, proceed to the "Payments" section.
- **Step 2**: Select your payment method (e.g., credit card, PayPal).
- **Step 3**: Review the payment details and confirm the transaction.
- **Step 4**: You will receive a payment receipt after successful processing.

### 4. Leaving Reviews
- **Step 1**: Once your booking is completed, go to your booking history.
- **Step 2**: Select the vehicle or provider you want to rate.
- **Step 3**: Provide a rating (1-5 stars) and add a comment about your experience.
- **Step 4**: Submit the review.


## API Documentation


| **Endpoint**              | **Method** | **Description**                          | **Sample Request**                                           | **Sample Response**                                           |
|---------------------------|------------|------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------|
| **/users**                 | GET        | Retrieve user details                    | `GET /users/1`                                               | `{ "id": 1, "name": "John Doe", "email": "john.doe@example.com" }` |
|                           | POST       | Create a new user                        | `{ "name": "Jane Smith", "email": "jane.smith@example.com" }` | `{ "id": 2, "name": "Jane Smith", "email": "jane.smith@example.com" }` |
| **/providers**             | GET        | Retrieve provider details                | `GET /providers/3`                                           | `{ "id": 3, "name": "Provider Inc.", "email": "provider@example.com" }` |
|                           | POST       | Register a new provider                  | `{ "name": "Provider Inc.", "email": "provider@example.com" }` | `{ "id": 3, "name": "Provider Inc.", "email": "provider@example.com" }` |
| **/vehicles**              | GET        | Search for vehicles                      | `GET /vehicles?location=Berlin&vehicle_type=e-scooter`       | `[ { "id": 1, "vehicle_type": "e-scooter", "location": "Berlin" } ]` |
| **/bookings**              | POST       | Create a new booking                     | `{ "user_id": 1, "vehicle_id": 1, "start_time": "2025-04-08T10:00:00" }` | `{ "id": 1, "status": "completed", "start_time": "2025-04-08T10:00:00" }` |
|                           | DELETE     | Terminate a booking                      | `DELETE /bookings/1`                                          | `{ "message": "Booking with ID 1 has been terminated." }`     |
| **/payments**              | POST       | Process a payment                        | `{ "booking_id": 1, "user_id": 1, "amount": 2.50, "payment_method": "credit_card" }` | `{ "id": 1, "amount": 2.50, "payment_method": "credit_card" }` |
|                           | GET        | Retrieve payment details                 | `GET /payments/1`                                             | `{ "id": 1, "amount": 2.50, "payment_method": "credit_card" }` |

## Database Design

### ER Diagram:

![](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/Database-ER-Diagram.png?raw=true)

## Sample Data:

### Users

| id  | name         | email                   | password_hash      | role     | created_at        | updated_at        |
|-----|--------------|-------------------------|--------------------|----------|-------------------|-------------------|
| 1   | John Doe     | [john.doe@example.com](mailto:john.doe@example.com)     | hashed_password_123 | user     | 2025-04-08 10:00:00 | 2025-04-08 10:00:00 |
| 2   | Jane Smith   | [jane.smith@example.com](mailto:jane.smith@example.com)   | hashed_password_456 | user     | 2025-04-08 10:00:00 | 2025-04-08 10:00:00 |
| 3   | Provider Inc.| [provider@example.com](mailto:provider@example.com)     | hashed_password_provider | provider | 2025-04-08 10:00:00 | 2025-04-08 10:00:00 |

### Vehicles

| id  | provider_id | vehicle_type | model            | status    | location | price_per_unit | billing_model | created_at        |
|-----|-------------|--------------|------------------|-----------|----------|----------------|---------------|-------------------|
| 1   | 3           | e-scooter    | Model X          | available | Berlin   | 2.50           | per_hour      | 2025-04-08 10:00:00 |
| 2   | 3           | e-bike       | Model Y          | available | Berlin   | 5.00           | per_hour      | 2025-04-08 10:00:00 |
| 3   | 3           | car          | Tesla Model 3    | available | Berlin   | 20.00          | per_hour      | 2025-04-08 10:00:00 |
| 4   | 3           | bicycle      | Giant            | in_use    | Berlin   | 3.00           | per_hour      | 2025-04-08 10:00:00 |

### Bookings

| id  | user_id | vehicle_id | start_time           | end_time            | status      |
|-----|---------|------------|----------------------|---------------------|-------------|
| 1   | 1       | 1          | 2025-04-08 10:00:00  | 2025-04-08 11:00:00 | completed   |
| 2   | 2       | 3          | 2025-04-08 11:00:00  | 2025-04-08 13:00:00 | in_progress |
| 3   | 1       | 2          | 2025-04-08 13:00:00  | 2025-04-08 15:00:00 | cancelled   |

### Payments

| id  | booking_id | user_id | amount | payment_method | payment_time        |
|-----|------------|---------|--------|----------------|---------------------|
| 1   | 1          | 1       | 2.50   | credit_card    | 2025-04-08 10:00:00 |
| 2   | 2          | 2       | 40.00  | paypal         | 2025-04-08 11:00:00 |
| 3   | 3          | 1       | 10.00  | credit_card    | 2025-04-08 13:00:00 |

### Ratings

| id  | user_id | vehicle_id | rating | comment                                      | created_at        |
|-----|---------|------------|--------|----------------------------------------------|-------------------|
| 1   | 1       | 1          | 5      | Great experience with the e-scooter!         | 2025-04-08 10:00:00 |
| 2   | 2       | 3          | 4      | Tesla was good, but the ride could be smoother. | 2025-04-08 11:00:00 |
| 3   | 1       | 2          | 3      | The e-bike was okay, but it had some issues with the brakes. | 2025-04-08 13:00:00 |


------------------------------------------------------------------------------------------

Deployment:

Setup Instructions:
Steps to deploy the platform using Docker.
Environment variables and configuration files.
Running Locally:
Instructions for running the platform on a local machine.

Future Enhancements

Planned Features:
Integration with external payment gateways.
Support for additional vehicle types.
Advanced analytics for providers.