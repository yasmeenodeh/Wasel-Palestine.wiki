# Architecture Diagram
## Overview
The project follows a Modular Monolith Architecture with internal separation by responsibility:

- application  
- domain  
- infrastructure  

## Main Modules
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
Client  
→ Versioned REST API (/api/v1)  
→ Controllers  
→ Application Services  
→ Domain Services / Policies  
→ Infrastructure Repositories / External API Clients  
→ MySQL + External Providers  