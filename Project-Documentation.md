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

{
Description of the application functions you have implemented with reference to the task of the scenario (_Lab Assignment 2, Task 2.1_)
}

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

## Architecture design

{
Describe the design of your architecture here, e.g. using UML models (class diagrams of the domain concepts, component diagrams of the microservice artifacts, deployment diagrams, etc.) and textual explanations.
}

Microservice Architecture:
- Overview of services: User Service, Provider Service, Vehicle Service, Booking Service, Payment Service.
- Component diagrams for service interactions.

Deployment Diagram:
- Cloud-based deployment with load balancers, databases, and service instances.

Technology Stack:
- Java/Kotlin with Spring Framework.
- PostgreSQL for the sample database.
- REST APIs for communication.

## Implementation

### Technologies

{
List the technologies you used to implement your architecture design, briefly describe the general purpose of each technology and why you chose that technology in light of your architecture design.
}

Technologies:
- Spring Framework: For building microservices.
- PostgreSQL: For managing the sample database.
- Docker: For containerization.
- Swagger/OpenAPI: For API documentation.


### Solution architecture

{
Describe the solution architecture of your application here, i.e. how you implemented your architecture design with which of the technologies used.
}

Solution Architecture:
- Explanation of how services interact to fulfill requirements.
- Example workflows for booking and payment.

--------------------------------------------------------------------------------
User Guide

For Providers:
Steps to register and manage vehicles.
Monitoring fleet status.
For Users:
Searching and booking vehicles.
Making payments and leaving reviews.

API Documentation

Endpoints:
users: User account management.
/providers: Provider account and vehicle management.
/vehicles: Vehicle search and filtering.
/bookings: Booking and termination.
/payments: Payment processing.
Sample Requests and Responses:
Example JSON payloads for each endpoint.

Database Design

ER Diagram:

![](https://github.com/IanMurnane/dmsa-sose25-Binary-Codesmiths/blob/main/Documentation/Images/Database-ER-Diagram.png?raw=true)

Sample Data:
Predefined users, providers, and vehicles for testing.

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