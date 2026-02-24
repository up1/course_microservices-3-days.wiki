# Post-test exam

## 1. When decomposing a system, what is the risk of creating 'Distributed Monoliths'?
* A. Services use different programming languages
* B. The database is too small for the number of services
* **C. Services a tightly coupled that they must be deployed together**
* D. There are too many services for the deployment team

## 2. Which pattern is used to maintain data consistency across multiple services without distributed transactions?
* A. Two-phase commit (2PC)
* **B. Saga pattern**
* C. Clide-side join
* D. Shared database

## 3. What does the 'CAP Theorem' suggest about distributed data systems?
* A. Cloud-native app
* B. Database performance
* C. All services must be consistent ay all time
* **D. Provide 2 of 3 from Consistency, Availability and Partition tolerance**

## 4. Which design principle advocates for 'Smart Endpoints and Dumb Pipes'?
* A. Layer architecture
* B. Big ball of mud
* **C. Microservices communication**
* D. Hexagonal architecture

## 5. What is the primary purpose of a 'Circuit Breaker' in microservices?
* A. To load balance requests across instances
* B. To speed up database queries
* C. To encrypt traffic between services
* **D. To prevent a failure in one service from cascading to others**

## 6. CQRS (Command Query Responsibility Segregation) is best used when?
* A. Data consistency is not important
* B. You want to use a single SQL database for everything
* **C. Read and write workload have very different performance requirements**
* D. The system has very few users

## 7. Why is 'Observability' more difficult in Microservices than in Monoliths?
* A. All services must share the same log file
* **B. Requests cross multiple network boundaries and services**
* C. Microservices produce less log data
* D. There are fewer tools for microservices

## 8. When applying the 'Database per Service' pattern, how should a system handle a business requirement that needs to join data from the 'Orders' service and the 'Customer' service?
* **A. Implement API Composition to fetch data from both services and join them at the UI or Gateway level**
* B. Denormalize all customer data into the Orders database to avoid the join entirely
* C.Grant the Orders service read-only access to the Customer service's database
* D. Create a shared view in a central database that both services use

## 9. Which component is primarily responsible for cross-cutting concerns like SSL termination, rate limiting, and request routing in a microservices cluster?
* A. Configuration server
* B. Service registry
* C. Message broker
* **D. API gateway**

## 10. In a distributed system, why is 'Idempotency' critical when implementing retries for service-to-service communication?
* **A. It ensures that making the same request multiple times has the same effect as a single request**
* B. It guarantees that the service will never fail during a retry
* C. It allows services to skip the authentication step on subsequent calls
* D. It reduces the total number of network packets sent during a retry

## 11. A 'Service Mesh' is most useful for managing which aspect of a microservices environment?
* A. Designing the database schema for each microservice
* **B. Inter-service communication, observability, and security at the infrastructure level**
* C. Writing business logic for the frontend applications
* D. Reducing the cost of cloud storage

## 12. What is the role of an 'Anti-Corruption Layer' (ACL) when integrating a new microservice with a legacy monolith?
* **A. To translate between the modern service's domain model and the legacy system's model**
* B. To act as a firewall against SQL injection attacks
* C. To force the monolith to adopt microservices standards
* D. To automatically delete old data from the legacy system 

## 13. In the context of 'Chaos Engineering', what is the purpose of 'Injecting Faults' into a production-like environment?
* A. To save money by turn off unused services
* B. To test to performance of system
* C. To purpose lower the system's availability for maintenance
* **D. To verify the system's resilience and ability to handle unexpected failures**

## 14. When designing for 'Read vs Write' (CQRS), what is a 'Read Model'?
* **A. Denormalized data structure for UI view or query**
* B. Replica of the main database that is strictly read-only
* C. Set of unit tests for the database
* D. Architectural diagram showing how data flows through the system

## 15. Why is 'Database Sharding' harder to manage than a single large database?
* **A. It requires complex logic to route queries and handle joins across shards**
* B. It makes the database take up more physical space
* C. It prevents the use of indexes
* D. It forces the use of only NoSQL databases

## 16. In Microservices, what is 'Blue-Green Deployment' used for?
* A. Monitoring the power usage of the server
* **B. Reducing downtime and risk by running two identical production environments**
* C. Changing the color theme of the user interface
* D. Ensuring that the database is always consistent

## 17. What is the main benefit of Asynchronous communication using a Message Broker?
* A. Elimination of all network latency
* B. Guarantee delivery in exactly 1 miliseconds
* **C. Temporal decoupling (sender and receiver don't need to be online at the same time)**
* D. Instant feedback to the user

## 18. What is 'Backpressure' in a distributed system?
* **A. A signal from a consumer to a producer to slow down the rate of data**
* B. A security attack that floods the network
* C. Increasing the CPU speed when the database is slow
* D. Deleting old messages that haven't been read

## 19. Which of these is a valid 'Pro' of Microservices?
* A. Elimination of network failures
* **B. Technological Heterogeneity (using different tech stacks)**
* C. Simplify testing
* D. Lower total cost of ownership

## 20. Which of these is a significant 'Con' of the Microservices architecture?
* **A. Difficulty in maintaining data consistency**
* B. Being forced to use only one database technology
* C. Code becoming too simple to understand
* D. The inability to scale

