## JPMorgan Midas Simulation Project (Re‑Implementation)
This repository contains my complete re‑implementation of the JPMorgan Chase & Co. – Midas Virtual Experience Program.  
It demonstrates backend engineering skills using Apache Kafka, Spring Boot, and H2 Database to simulate a real‑world transaction processing pipeline.

## Project Overview
The project simulates a transaction pipeline that:
- Consumes messages from Kafka
- Validates sender and recipient accounts against H2 database
- Updates balances for valid transactions
- Discards invalid transactions with clear logging

This project was re‑implemented and tested locally using IntelliJ and Maven, and can be extended for deployment on cloud platforms (Heroku, Render, AWS) to run as a live backend service.

## Tech Stack
- Java 17
- Spring Boot
- Apache Kafka
- H2 Database
- Maven
- IntelliJ IDEA

## Project Structure
Midas-Project/  
├── pom.xml  
├── README.md  
├── certificate.pdf  
└── src/  
     ├── main/java/com/midas/...     # Kafka consumers, models, services, repositories  
     └── main/resources/             # application.yml, data.sql

## Certificate
[View Certificate](JPmorgan_certfication.pdf)