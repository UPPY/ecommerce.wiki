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




Technology choices

1. Product catalogue needs to be served with minimal latency. So a distributed redis cache can be used. The actual storage can be in a NoSQL since the product attributes can be unstructured. Can use cosmos or dynamo db
2. User management can be done using a standard OAUTH2 provider like OKTA, PING or MS Azure AD. The references to the users can be stored in SQL db
3. For managing orders a transactional RDBMS will ensure consistency. Will use a hosted db like cockroach or leverage Azure SQL
4. The payment service will use RDBMS (A different schema on same db server instance or a different db)
5. All above services will be Microservices hosted in a managed K8S env like cloud foundry or open shift.
6. The recommendation system service can also be run as a service that front ends the summary of map reduce jobs that can be run. Apache spark or plain Hadoop can be leveraged for compute
7. A reverse proxy like KONG or Azure API management service can be used to enforce API security settings and rate limiting
8. A traffic manager can be sued to route traffic based on latency




