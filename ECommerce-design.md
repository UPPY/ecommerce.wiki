Logical business areas

1. User management, login and registration
2. Product catalogue management
3. Order management (subsumes cart management)
4. Recommendation systems (top sellers, offers based on previous purchase history etc)
5. Payment management
6. Vendor management

Use cases and persona

1. Vendors should have a mechanism to register and add products to catalogue
2. Customers should be able to browse product catalogue, add items to shopping cart and place an order.

Entity relations

1. User (This will be managed using an IDP like Azure AD or OKTA etc)
2. Product (Has a reference to category)
3. Product Category 
3. Order (Has a reference to Product and 
4. 

Key architecture goals

1. To be able to meet the following quantum of load to start with and eventually scale
 a. Total registered users 1 Million
 b. DAU 1000 users
 c. Total orders placed per day 1000
2. Availability of 99.95
2. Cyber security (To be able to secure the service)
3. Response times < 1 second for product catalogue
4. Response time < 3 seconds for order confirmation (subject to the response from PGI)
5. Strong consistency guarentees.

Logical architecture diagram

The following will be list of Microservices
1. Product catalogue management
2. Usermanagement
3. Order management
4. Recommendation systems (may need map reduce jobs)
5. payment service


