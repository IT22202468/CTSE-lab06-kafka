# Event-Driven Architecture with Kafka

event-driven microservices flow using Spring Boot and Apache Kafka.

## Overview

- API Gateway receives client requests.
- Order Service accepts orders and publishes events to Kafka.
- Inventory Service consumes order events and updates stock.
- Billing Service consumes order events and generates invoices.

## Architecture

Client -> API Gateway (8080) -> Order Service (8081) -> Kafka topic (order-topic) -> Inventory Service (8082)
																																								-> Billing Service (8083)

## Services and Ports

- API Gateway: 8080
- Order Service: 8081
- Inventory Service: 8082
- Billing Service: 8083
- Kafka broker: localhost:9092

## Tech Stack

- Java 17
- Spring Boot 3.5.11
- Spring Cloud Gateway (MVC)
- Spring Kafka
- Apache Kafka
- Maven

## Prerequisites

Install and verify the following:

- Java 17+
- Maven (or use each service's Maven wrapper)
- Apache Kafka running on localhost:9092

If Kafka is not running locally, all services depending on Kafka will fail to process events.

## Project Structure

- api-gateway: routes incoming HTTP requests to Order Service
- order-service: exposes order API and publishes order events
- inventory-service: consumes order events for inventory updates
- billing-service: consumes order events for billing/invoice generation
- example-order-request.json: sample request body for creating an order

## API Route

The gateway forwards order requests to Order Service:

- POST /orders

Request JSON format:

```json
{
	"orderId": "ORD-001",
	"productName": "Laptop",
	"quantity": 2,
	"price": 1200.50
}
```

## Run the Lab

Open separate terminals and start services in this order.

1. Start Kafka (and ZooKeeper if your Kafka distribution requires it).
2. Start Order Service.
3. Start Inventory Service.
4. Start Billing Service.
5. Start API Gateway.

### 1) Start Order Service

```powershell
cd order-service
.\mvnw spring-boot:run
```

### 2) Start Inventory Service

```powershell
cd inventory-service
.\mvnw spring-boot:run
```

### 3) Start Billing Service

```powershell
cd billing-service
.\mvnw spring-boot:run
```

### 4) Start API Gateway

```powershell
cd api-gateway
.\mvnw spring-boot:run
```

## Test the Flow

Send an order through the API Gateway:

```bash
curl -X POST "http://localhost:8080/orders" \
	-H "Content-Type: application/json" \
	-d @example-order-request.json
```

Expected HTTP response:

Order Created & Event Published

Expected consumer logs:

- Inventory Service prints:
	- Inventory Service Received Order: ...
	- Stock Updated
- Billing Service prints:
	- Billing Service Received Order: ...
	- Invoice Generated

## Build and Test

Run tests in each service:

```powershell
cd order-service; .\mvnw test
cd ..\inventory-service; .\mvnw test
cd ..\billing-service; .\mvnw test
cd ..\api-gateway; .\mvnw test
```

## Troubleshooting

- Connection refused to Kafka:
	- Verify broker is running on localhost:9092.
- No logs in consumer services:
	- Confirm Inventory and Billing services are running.
	- Ensure the topic name is order-topic.
- Gateway request fails:
	- Confirm API Gateway is running on port 8080.
	- Confirm Order Service is running on port 8081.

