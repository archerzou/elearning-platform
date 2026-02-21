#  Archer's E-Learning Platform

This project is an online learning platform that allows instructors to upload courses, and students can access and watch them. The project uses Microservices Architecture to build the backend, Nextjs for the client web, React for the admin web and Flutter for the mobile app.

## Architecture

![Architecture](images/architecture.png)

## Development Phases
- Phase 1: Foundation & Infrastructure (Week 1-2)
  - Project Setup & Architecture
  - Set up Docker and Docker Compose for local development
  - Infrastructure Services 
  - Set up MySQL and MongoDB containers 
  - Configure Redis for caching 
  - Set up RabbitMQ for message queuing 
  - Configure Elasticsearch, Filebeat, and Kibana stack 
  - Implement health check endpoints for all services

- Phase 2: Core Backend Services (Week 3-6)
  - API Gateway (Ocelot)
  - User Service 
  - Email Service (Node.js/Express)
  - Storage Service (Golang)

- Phase 3: Course Management & Video Processing (Week 7-10)
  - Course Service (ASP.NET Core 8) 
  - Video Processing Service (Golang)
  - Quiz Service (Node.js/Express)

- Phase 4: Learning & Interaction (Week 11-13)
  - Learning Service (ASP.NET Core 8)
  - Comment Service (Node.js/Express)

- Phase 5: Payment & Monetization (Week 14-16)
  - Payment Service (Golang)
  - Instructor Dashboard Service (ASP.NET Core 8) 
  - Coupon Service (Node.js/Express)

- Phase 6: Admin & Analytics (Week 17-18)
  - Admin Service (ASP.NET Core 8)
  - Analytics Service (Node.js/Express)

- Phase 7: Frontend Development (Week 19-24)
  - Client Web (Next.js 14)
  - Admin Web (React)
  - Mobile App (Flutter)

- Phase 8: Testing & Optimization (Week 25-26)
  - Testing 
  - Deployment & DevOps

- Phase 9: Documentation & Launch (Week 27-28)
  - Documentation 
  - Launch Preparation

## Frontend Layer
- Client Web: Next.js 15 application for students 
- Admin Web: React application for administrators 
- Mobile App: Flutter application for iOS/Android

## API Gateway Layer
- Ocelot API Gateway: Single entry point for all client requests
- Request routing
- Authentication
- Rate limiting
- Request/response transformation

## Key Features Implementation Notes
- Video Processing: Uses FFmpeg to generate HLS segments with multiple resolutions
- Email System: Async processing with retry logic
- Payment: PayPal integration with webhook handling
- Search: Elasticsearch for course search with filtering
- Caching: Redis for frequently accessed data
- Logging: Centralized logging with Kibana dashboards
- Monitoring: Health checks and metrics collection