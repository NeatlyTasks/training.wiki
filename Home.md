# Neatly API Wiki

Welcome to the official documentation for the **Neatly API**, the backend service for the Neatly household management application. This wiki provides comprehensive guides to help developers and users interact with the API effectively. Whether you're setting up the backend or integrating with our endpoints, this documentation is your go-to resource.

## Overview
Neatly is a household management application designed to streamline tasks, events, and collaboration within a household. The backend API, built with FastAPI, SQLAlchemy, PostgreSQL, and Pydantic, provides a robust interface for managing members, households, events, tasks, and more. This wiki focuses on how to use the API endpoints and set up the backend environment.

## Getting Started
To begin using the Neatly API, familiarize yourself with the following key sections:

- **[Backend Setup Guide](https://github.com/NeatlyTasks/training/wiki/Backend-Setup-Guide)**: Learn how to set up the Neatly backend, including dependencies, configuration, and deployment instructions.
- **Endpoint Guides**:
  - **[Authentication Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Authentication)**: Understand how to authenticate users and select households to obtain JWT tokens for accessing protected resources.
  - **[Event Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Event)**: Discover how to create, update, delete, and search events, as well as manage event attendees within a household.
  - **[Member Endpoint Guide](https://github.com/NeatlyTasks/training/wiki/Endpoint-Guide:-Member)**: Explore how to manage user accounts, including creating, updating, deleting, and searching members, as well as handling favorites.

## Key Features
- **Authentication**: Secure user login and household selection with JWT-based authentication.
- **Event Management**: Create, modify, and search household events, with support for attendees and tags.
- **Member Management**: Register, update, and manage user accounts, including favoriting tasks or projects.
- **Household Context**: Restrict operations to specific households for enhanced security and organization.

## How to Use This Wiki
- **Developers**: Use the [Backend Setup Guide](https://github.com/NeatlyTasks/training/wiki/Backend-Setup-Guide) to configure the backend and the endpoint guides to integrate with the API.
- **End Users**: Refer to the endpoint guides for detailed instructions on interacting with the API, including example requests and error codes.
- **Support**: For questions or issues, contact the Neatly API support team at [support@neatly.app](mailto:support@neatly.app) (WIP).

## Contributing
This wiki is a living document. If you have suggestions for improvements or additional documentation, please reach out to the Neatly team.

---

*Last updated: June 21, 2025*