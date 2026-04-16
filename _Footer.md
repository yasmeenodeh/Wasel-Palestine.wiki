# Architecture Diagram

![Architecture](advanced_wasel_palestine.png)

## Overview
The system follows a **Modular Monolith Architecture**, where the application is structured into clearly separated layers based on responsibility.

## Layers
The architecture is divided into the following core layers:

- **Application Layer** → handles use cases and orchestration  
- **Domain Layer** → contains business logic and rules  
- **Infrastructure Layer** → manages database access and external integrations  

## Main Modules
The system is organized into feature-based modules:

- auth  
- checkpoints  
- incidents  
- reports  
- alerts  
- route-estimation  
- external-intelligence  
- reference-data  
- audit-logs  

## High-Level Flow
The request lifecycle flows through the system as follows:

Client  
→ Versioned REST API (`/api/v1`)  
→ Controllers  
→ Application Services  
→ Domain Services / Policies  
→ Infrastructure (Repositories & External API Clients)  
→ MySQL Database & External Providers  

## Design Rationale
This architecture was chosen to:

- ensure **maintainability** through modular separation  
- support **scalability** by isolating responsibilities  
- enable **clean code practices** and easier testing  
- allow future transition to microservices if needed  