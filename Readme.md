# Fullstack E-Commerce Application

A full-stack e-commerce application built with Vue.js and Spring Boot. The system provides product browsing, shopping cart management, user accounts and order processing with integrated online payments.

## Features

- **Product Catalog** - Browse products, view detailed descriptions, prices, availability and technical specifications.
- **Product Categories** - Browse products grouped into categories such as processors, graphics cards, laptops, RAM and motherboards.
- **Search and Sorting** - Search for products and sort results by price.
- **Shopping Cart** - Add products to the cart and manage selected items before checkout.
- **User Authentication** - Register and log in using local accounts or Google OAuth 2.0.
- **User Profiles** - View and update personal information and delivery addresses.
- **Order Management** - Create orders, track their status and view order history.
- **Online Payments** - Process payments through Stripe Checkout and handle payment notifications using webhooks.
- **Email Notifications** - Send email notifications related to order processing.
- **Asynchronous Processing** - Use Apache Kafka to handle events related to orders, payments, inventory and email notifications.

## Architecture

The application consists of two main parts:

- **Frontend** - A Vue.js single-page application that provides the user interface and communicates with the backend through HTTP requests.
- **Backend** - A Spring Boot application exposing a REST API, handling authentication, business logic, database operations and external service integrations.

The backend is organized into functional modules responsible for users, products, orders and payments. Apache Kafka is used for asynchronous communication between selected components.

## Technologies

**Frontend**
- JavaScript
- Vue.js 3
- Vue Router
- Axios
- Bootstrap
- Vite

**Backend**
- Java 17
- Spring Boot 3.5
- Spring Web
- Spring Data JPA
- Hibernate
- Spring Security
- Spring OAuth2 Client
- Spring Validation
- Spring Mail
- Lombok
- Maven

**Database and Integrations**
- PostgreSQL
- Apache Kafka
- Docker Compose
- Stripe API
- Google OAuth 2.0

## Running the Application

### Prerequisites

- Java 17
- Node.js and npm
- Docker and Docker Compose
- Maven (or the included Maven Wrapper)

### 1. Start the Database and Kafka

From the repository root directory, run:

```bash
docker compose up -d
```

This starts PostgreSQL, Kafka, Zookeeper and the Kafka UI.

### 2. Configure the Backend

Create an `application-local.properties` file in `backend/src/main/resources`.

Configure the required credentials and integration settings, including Google OAuth, Stripe and email access.

### 3. Start the Backend

Run `UczelniaApplication.java` from the `backend` module.

The backend API is available at:

```text
http://localhost:8080/api/
```

### 4. Start the Frontend

From the `frontend` directory, run:

```bash
npm install
npm run dev
```

The frontend is available at:

```text
http://localhost:5173/
```

### 5. Optional: Kafka UI

The Kafka UI is available at:

```text
http://localhost:2137
```

It can be used to inspect Kafka topics and messages.

### 6. Stripe Webhooks

To test Stripe webhook handling locally, install the Stripe CLI and run:

```bash
stripe listen --forward-to localhost:8080/api/webhooks/stripe
```

Add the generated webhook signing secret to `application-local.properties`.
