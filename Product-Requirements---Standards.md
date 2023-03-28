 # Intuitive light weight UI 

Our choice of preferenc would be Material UI ,  is an open source library of UI components for React that follow the Google Material Design guidelines. It provides a set of pre-built UI components for creating responsive UI. So it will increase the development speed and also as we need integration google maps would be easier.

# Scalable applications and Database

" During peak hours, it's not uncommon for online movie ticketing systems to receive thousands or even tens of thousands of hits per minute. This high traffic can put a strain on the system's servers, so it's important to ensure that the system is scalable and can handle large amounts of traffic without slowing down or crashing. " - From web


Some of the features we will implement for application
1. Auto Scaling
2. Load Balancing 
3. CDN
which will help us in distributing  the traffic across multiple servers to prevent overloading any single server. 
PostgreSQL database would be used with options of multiple server copies and more connections.

Fault Tolerance and Circuit breaker will also be implemented.


# Payment Gateway

The payment gateway should be secure and support various payment methods such as credit cards, PayPal, and other payment gateways.

# Security

We will integrate to the Identify provider system for user login.

1. Security should be a top priority for an online movie booking system. Users' sensitive information such as payment details should be encrypted and stored securely. The system should also protect against common threats such as SQL injections, cross-site scripting, and brute-force attacks.
Threat Modeling woud also be done for the key components

2. There would be multiple roles so the component and  APi would have scope defined to roll up to the roles . 

3. Instance Based authorisation specially on the order view, theatre view and editing .
4. As we are storing personal data and sensitive data we also have to adhere to GDPR

# SMS and Email Integration

email or SMS notifications to users about their booking status.

# Open API 

To provide secure integration with other systems.

# Dashboard
The system should provide analytics about user behavior, ticket sales, and revenue. 

# Support Offline Viewing

Browser web storage would be used. ( javacripting )
In furture scope mobile app can have local storage for rendering


# Region Based Deployment 

To Support multiple reason we will have different deployment and domain for each country. 
Hence speration of content is achieved via deployment but same codeline.

Any country specific extension / validation is required thos can be achived by country specific exits and UI's which is based on the configuration.








