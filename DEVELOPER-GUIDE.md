# Crudapi Admin Web: The Ultimate Guide

## Introduction

Welcome to the comprehensive guide for Crudapi Admin Web, a powerful and intuitive web interface for managing your Crudapi instances. This document will provide you with a deep understanding of the project's architecture, features, and functionality, enabling you to leverage its full potential.

### What is Crudapi Admin Web?

Crudapi Admin Web is a single-page application (SPA) built with Vue.js and the Quasar framework. It provides a user-friendly interface for managing your Crudapi data, including:

-   **Connecting to multiple data sources:** Seamlessly switch between different databases and manage them from a single interface.
-   **Metadata management:** Create, read, update, and delete tables, sequences, and relationships with ease.
-   **Business data management:** Perform CRUD operations on your business data through a dynamic and intuitive interface.
-   **SQL execution:** A built-in SQL editor for running queries and managing your database directly.
-   **User and permission management:** Control access to your data with a robust user and permission system.

## Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

-   Node.js (>= 10.18.1)
-   NPM (>= 6.13.4) or Yarn (>= 1.21.1)

### Installation

1.  Clone the repository:

    ```bash
    git clone https://github.com/crudapi/crudapi-admin-web.git
    ```

2.  Install the dependencies:

    ```bash
    npm install
    ```

### Configuration

The application's configuration is located in the `quasar.conf.js` file. The most important setting is the `devServer.proxy.target` property, which should point to your Crudapi backend server.

```javascript
devServer: {
  // ...
  proxy: {
    "/api/*": {
      target: "http://your-crudapi-backend.com",
      changeOrigin: true
    }
  }
}
```

### Running the Application

To run the application in development mode, use the following command:

```bash
npm run dev
```

This will start a local development server on port 8080.

## Project Structure

The project follows a standard Vue.js project structure, with a few additions from the Quasar framework.

```
.
├── src
│   ├── api
│   ├── assets
│   ├── boot
│   ├── components
│   ├── css
│   ├── i18n
│   ├── layouts
│   ├── models
│   ├── pages
│   ├── plugins
│   ├── router
│   ├── service
│   ├── store
│   └── utils
├── public
├── docker
└── ...
```

### Key Directories

-   **`src/`**: This directory contains the application's source code.
    -   **`boot/`**: Quasar-specific bootstrapping files.
    -   **`components/`**: Reusable Vue components.
    -   **`layouts/`**: Application layouts, such as the main layout with the header and sidebar.
    -   **`pages/`**: Application pages, which are mapped to routes.
    -   **`router/`**: Client-side routing configuration.
    -   **`service/`**: Business logic and API communication.
    -   **`store/`**: Vuex store for state management.
-   **`public/`**: Static assets that are copied directly to the build output.
-   **`docker/`**: Docker-related files for building and running the application in a container.

## Architecture

Crudapi Admin Web is built on a modern and robust architecture that is designed for scalability and maintainability.

### Frontend

-   **Vue.js:** A progressive JavaScript framework for building user interfaces.
-   **Quasar Framework:** A high-performance Vue.js framework for building responsive websites, PWAs, SSR, mobile and desktop apps.
-   **Vuex:** A state management pattern and library for Vue.js applications.
-   **Axios:** A promise-based HTTP client for the browser and Node.js.

### Backend

Crudapi Admin Web is designed to work with a Crudapi backend server. The backend server provides a RESTful API for managing your data.

## Features

### Data Source Management

Crudapi Admin Web allows you to connect to multiple data sources, making it easy to manage all of your data from a single interface. The application's routing is designed to handle multiple data sources, with the `:dataSource` parameter being used to specify the current data source.

### Metadata Management

The application provides a comprehensive set of tools for managing your database schema.

-   **Tables:** Create, read, update, and delete tables.
-   **Sequences:** Manage database sequences.
-   **Relationships:** Define and manage relationships between tables.

### Business Data Management

Crudapi Admin Web provides a user-friendly interface for managing your business data.

-   **CRUD Operations:** Perform create, read, update, and delete operations on your data.
-   **Data Import/Export:** Import and export data in various formats.
-   **Dynamic Forms:** The application's forms are dynamically generated based on your database schema.

### SQL Editor

The built-in SQL editor allows you to run queries and manage your database directly from the application. The editor uses CodeMirror for syntax highlighting and other features.

### User and Permission Management

Crudapi Admin Web includes a robust user and permission system that allows you to control access to your data. You can create users, assign roles, and define permissions for each role.

## Conclusion

Crudapi Admin Web is a powerful and feature-rich application that simplifies the management of your Crudapi instances. Its intuitive interface, robust architecture, and comprehensive feature set make it an essential tool for any developer working with Crudapi. We hope this guide has been helpful in understanding the project and its capabilities. If you have any questions or feedback, please feel free to contact us.
