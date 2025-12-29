---
name: mindicity-api-steering
version: 1.0.0
description: Kiro Power providing common steering files for Mindicity API development
author: Mindicity Team
tags: [api, nestjs, steering, guidelines, best-practices]
---

# Mindicity API Steering Power

## Description

This Kiro Power provides common steering files and best practices for REST API development in the Mindicity project. It includes comprehensive guidelines for architecture, coding standards, testing, and documentation.

## Provided Steering Files

### 1. mindicity-api-base-steering.md

**Inclusion**: Always

Complete guide for Mindicity API development including:

- **Mandatory creation process** via bootstrap
- **Tech stack**: Node.js, NestJS, Fastify, Pino, Zod, TypeScript
- **Architecture**: Separation between Controller (DTO), Service (Interface), Infrastructure
- **Implementation patterns**: Module, Controller, Service, DTO, Interface
- **Database**: SqlQueryBuilder mandatory for standard queries, raw SQL only for complex cases
- **Logging**: ContextLoggerService with centralized logging in infrastructure layer
- **Testing**: Unit tests (>80% coverage) and E2E tests
- **Code Quality**: ESLint with strict mode rules, naming conventions, security rules
- **Documentation**: JSDoc and Swagger API
- **Security**: Gateway-managed authentication, no guards in endpoints

### 2. mindicity-api-bootstrap-steering.md

**Inclusion**: Always

Step-by-step guide for bootstrapping new API projects from template:

- **Official Mindicity template repository**
- **User input validation process**
- **File renaming operations** in precise order
- **Content replacement** for class names, imports, routes
- **Mandatory verification steps** (build, lint, test)
- **Post-bootstrap instructions** for initial configuration

## Power Usage

### Installation

1. Clone this repository to an accessible directory:

```bash
git clone <repository-url> ~/kiro-powers/mindicity-api-steering
```

1. Configure the power in your Cline project by adding it to the MCP configuration file.

### In Cline

Once configured, the steering files will be automatically available when working on Mindicity API projects. Cline will use these steering files as reference for:

- Creating new API projects following the bootstrap process
- Developing new modules respecting Mindicity architecture
- Applying best practices for logging, testing, and documentation
- Implementing database queries with SqlQueryBuilder
- Configuring ESLint with production-ready rules

## Best Practices

### When creating a new API project

1. **Mandatorily** follow the bootstrap process described in `mindicity-api-bootstrap-steering.md`
2. Do not create APIs from scratch or from other templates
3. Always validate user input (project name, api name)
4. Verify that build, lint, and tests pass after bootstrap

### When developing new modules

1. Use patterns provided in `mindicity-api-base-steering.md`
2. Use SqlQueryBuilder for standard queries
3. Implement centralized logging in infrastructure layer
4. Maintain separation between DTO (Controller) and Interface (Service)
5. Do not add auth guards in endpoints (handled by gateway)

## Maintenance

### Updating Steering Files

To update the guidelines:

1. Modify files in `steering/`
2. Update version in `POWER.md` and `mcp.json`
3. Commit changes
4. Projects using this power will automatically receive updates

## Repository Structure

```
mindicity.kiro.api-steering/
├── POWER.md                                    # This file
├── mcp.json                                    # MCP Configuration
├── steering/
│   ├── mindicity-api-base-steering.md         # Base API development guide
│   └── mindicity-api-bootstrap-steering.md    # Project bootstrap guide
└── README.md                                   # Repository documentation
```

## Support

For questions or suggestions about the steering files, contact the Mindicity team or open an issue in the repository.
