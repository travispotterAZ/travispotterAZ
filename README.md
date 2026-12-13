# Hi, I'm Travis

I'm a Computer Science & Engineering senior at the University of Arizona (graduating Spring 2027), from Whistler, BC. I build cloud and distributed systems and the infrastructure that keeps them reliable: test pipelines, CI/CD, authentication and deployment.

This past summer I was an E2E Automation & CI Intern at Metronomics, where I cut our end-to-end test suite's runtime from about 17 minutes to under 5 while growing it from 111 to 182 tests.

---

## What I'm Working With

**Languages:** Java · JavaScript/TypeScript · Python · C · C++ · SQL · Verilog  
**Cloud & Infrastructure:** AWS (ECS, RDS, IAM, IoT Core, Lambda, DynamoDB, Cognito, EC2) · Docker · CI/CD  
**Frameworks & Tools:** Spring Boot · Spring Cloud · React · Node.js · Keycloak · JMS (ActiveMQ Artemis) · RabbitMQ · Playwright · Gatling · Git  
**Areas:** Cloud-native & microservices · Test infrastructure · IoT · Computer architecture & FPGA design · Operating systems · Databases

---

## Featured Projects

**[CertainlyInStock: Microservice Online Storefront](https://github.com/travispotterAZ/CertainlyInStock_AnOnlineStorefront)**  
An online store built as seven Spring Boot microservices behind an API gateway, with Eureka service discovery and a database per service. Keycloak handles login and roles, checkouts update stock asynchronously over JMS, Zipkin traces requests across services, and Gatling load-tests the system. Runs with one Docker Compose command. *(SFWE 410: Cloud Native, Fall 2026)*

**[SmartVent: IoT Climate Control](https://github.com/travispotterAZ/ece413_WebDevIoT_FinalProject_SmartVent)**  
Monitors temperature and humidity in two rooms and opens or closes each room's vent, automatically from a threshold or manually from a web dashboard. nRF52840 sensor nodes talk to an ESP32-S3 gateway over BLE, which connects to AWS IoT Core over MQTT/TLS; Lambda, DynamoDB, API Gateway and Cognito power the dashboard. *(ECE 413: Web Development & Internet of Things, Fall 2026)*

**[Pipelined MIPS Processor](https://github.com/travispotterAZ/ECE_369a_Fundamentals_of_Computer_Organization)**  
A fully pipelined 32-bit MIPS processor in Verilog, deployed on a Nexys4 DDR FPGA. Implements a 5-stage pipeline with hazard detection, branch resolution, and support for 20+ MIPS instructions.

**[Programming Contest Management System](https://github.com/travispotterAZ/SFWE405_Software_Architecture_and_Design)**  
A Spring Boot REST API with JPA persistence, eligibility-enforced team registration, and asynchronous person intake via RabbitMQ. Built incrementally across four assignments covering domain modeling, persistence, REST, and messaging.

**Currently building:** my senior capstone, a cloud-based AI mock oral exam platform for surgical trainees at the University of Arizona College of Medicine - Phoenix, with a team of five. I work on the web interface, core services and security planning, and lead CI/CD.

---

## About Me

When I'm not coding I'm usually outside: racing downhill and enduro mountain bikes with the UA Cycling Club, alpine skiing, shooting photography, or playing intramural sports.

📫 Reach me on [LinkedIn](https://www.linkedin.com/in/travis-potter-495698204)
