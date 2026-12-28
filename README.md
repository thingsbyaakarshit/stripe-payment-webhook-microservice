# Stripe Payment Webhook Microservice

A Java 17 Spring Boot microservice for securely receiving and processing Stripe payment webhooks.

## Objective

Build a reliable backend service that receives Stripe webhook events, verifies their signatures, processes events safely, and maintains payment status in a MySQL database.

## Technology Stack

- Java 17
- Spring Boot
- Maven
- Spring Data JPA / Hibernate
- MySQL
- Stripe (Test Mode)
- Postman
- Stripe CLI
- Git and GitHub

## Core Features

- Stripe webhook endpoint
- Webhook signature verification
- Stripe event processing
- Idempotency and duplicate-event prevention
- Payment status management
- Database persistence
- Error handling and logging
- Automated tests

## Project Scope

This repository contains only the Stripe Payment Webhook Microservice.

Frontend development, product catalogues, shopping carts, and complete e-commerce functionality are outside the scope.

## Project Status

Under development.