# Monolithic Architecture

Maintain single application service for whole application(WAR/EAR).
Issues
1. tightly couple and complex 
2. less scalability and growing application
3. deployment challenges
4. time consumption for deployment and start the application is high
5. need lots of coordination for code changes
6. hard to do technology upgrade


Pros
1. easy development
2. can test whole application and deploy

Solution - Microservice

# Microservices Architecture
Microservices architecture is an application architectural design pattern to divide application into specific multiple services rather than having a single service.

1. standalone loosely couple
2. high scalability - can easily extend the business logic
3. independent deployable - can deploy specific service without affecting to others.
4. team can work without high dependancy

Service Oriented Architecture
The application services communicate through a communicate protocol like enterprise service bus

Comparison SOA vs Microservices
Technology
SOA - communicate through Global web service specification like SOAP SMTP
      payload is heavy
Microservices -  REST/JSON Payload is light weight

Data Modal
SOA -  data modal is complex and large since the SOA handle one large service
Mocroservices -  data modal define for single micro service, hence its smaller than SOA

Database
SOA -  shared database
Microservice - service per database

Service Size
Monilithic > SOA > Microservices

Why Microservices?
1.can divide the larger scope into smaller services which is 
   - easy develop 
   - easy understanding
2. decouple and easy maintainability
3. faster development and deployment
5. less coordination and developer can work independently for each service.
6. issues are isolated and easy debugging
7. can easily do technology upgrade

But....
1. its complex to do end to end testing
2. you would have to go through multiple databases to do a single transaction and its challenging
3. 
