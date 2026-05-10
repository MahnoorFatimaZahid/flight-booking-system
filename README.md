# ✈️ Flight Booking System — Monorepo

A **scalable, microservices-based backend** for a flight booking system.  
This repository contains multiple **independent services** that work together to manage flights, bookings, and payments.

---

## Services (Top-Level Folders)

- **booking-service/**  
  Handles bookings: create, cancel, manage payments, and seat allocation.

- **airplane-service/**  
  Manages flight-related data: airplanes, airports, cities, seats, and flight search.

> Each service has its own `README.md` with **environment variables**, **database setup**, and **run instructions**.

---

## Architecture (High-Level)

- Each service runs independently and owns its domain data.  
- Services communicate via REST APIs.  
- Databases are **service-specific**:  
  - MySQL for airplane-service  
  - MongoDB (optional) for booking-service  


---

## Tech Stack

- **Node.js + Express/Fastify** — HTTP services  
- **TypeScript** — type safety and better maintainability  
- **Sequelize ORM** — MySQL integration for airplane-service  
- **MongoDB** — optional for booking-service  
- **JWT** — authentication and authorization  
- **Winston** — logging  
- **dotenv** — configuration management  

---

## Key Features

- **Flight Management**  
  - CRUD operations for flights, airplanes, airports, and cities  
  - Seat allocation and availability tracking  

- **Booking Management**  
  - Create, update, and cancel bookings  
  - Payment processing (integration-ready)  
  - Booking history and ticketing  

- **Security**  
  - JWT-based authentication  
  - Role-based access (admin / user)  

- **Microservices Architecture**  
  - Each service independently deployable  
  - Service-specific databases  
  - Easy to scale individual components  

- **Logging & Monitoring**  
  - Centralized logging with Winston  
  - Configurable environments  

---

## Running the System

1. Clone the repository:

```bash
git clone https://github.com/yourusername/flight-booking-system.git
cd flight-booking-system
