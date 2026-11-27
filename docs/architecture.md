# System Architecture

## 1. Introduction

The Library Management & Digital Library Platform is built using a separated frontend and backend architecture.

The system combines traditional library management capabilities with digital content services, user interaction, advanced search, and real-time communication.

The architecture is designed around a modular backend, a React-based frontend, RESTful APIs, and dedicated services for search and real-time communication.

## 2. High-Level Architecture

The application consists of the following primary components:

1. React.js Frontend
2. Node.js and Express.js Backend
3. MongoDB Database
4. Elasticsearch Search Engine
5. Real-Time Communication Layer
6. Server-Side File Storage
7. Progressive Web App (PWA)

### Architecture Overview

```mermaid
flowchart TB
    U[Web and Mobile Users]

    subgraph Frontend["Frontend Application"]
        R[React.js]
        M[Material UI]
        SPA[Single Page Application]
        PWA[Progressive Web App]
    end

    subgraph Backend["Backend Application"]
        API[REST API]
        AUTH[Authentication and Session Management]
        MOD[Modular Backend]
        WS[WebSocket / Socket.IO]
        FM[File Management]
    end

    DB[(MongoDB)]
    ES[(Elasticsearch)]
    FS[(Server File Storage)]

    U --> R
    R --> M
    R --> SPA
    R --> PWA

    SPA --> API
    SPA <--> WS

    API --> AUTH
    API --> MOD
    MOD --> DB
    MOD --> ES
    MOD --> FM
    FM --> FS
    WS --> DB
```

## 3. Frontend Architecture

The frontend is developed using React.js and follows a Single Page Application (SPA) approach.

The initial dashboard interface was based on a pre-built HTML template, which was adapted and converted into a React application.

### Main Frontend Technologies

- React.js
- Material UI
- JavaScript
- SPA Architecture
- Progressive Web App (PWA)

### Frontend Responsibilities

- Rendering the public website
- Displaying book catalogs and detailed book information
- Providing digital library interfaces
- Supporting online book viewing and downloads
- Providing audiobook playback and download interfaces
- Managing user account interfaces
- Supporting physical book reservation and borrowing workflows
- Providing private messaging and chat interfaces
- Displaying administrative dashboards and reports
- Supporting multilingual interfaces
- Providing dark and light themes
- Supporting responsive layouts for desktop and mobile devices

## 4. Backend Architecture

The backend is developed using Node.js and Express.js.

It is structured as a modular application, separating backend responsibilities into logical components.

### Backend Responsibilities

- Processing frontend API requests
- Managing authentication and user sessions
- Handling library operations
- Managing book records and categories
- Processing borrowing and reservation requests
- Managing digital books and audiobooks
- Handling user-submitted content
- Managing real-time communication
- Integrating Elasticsearch
- Managing file uploads and server-side storage
- Providing data and reports to the frontend
- Supporting external application integrations through APIs

## 5. API Architecture

The frontend and backend communicate through RESTful APIs.

The API layer provides access to application functionality and data while keeping frontend and backend implementations independent.

### API Responsibilities

- User authentication and account operations
- Book catalog management
- Digital library operations
- Physical book reservation and borrowing
- User content submissions
- Administrative operations
- Reporting and data retrieval
- Search requests
- File upload operations

The API architecture also allows other applications to integrate with the platform.

## 6. Database Architecture

MongoDB is used as the primary database.

It stores the application's structured and operational data.

### Main Data Domains

- Books and bibliographic information
- Authors, publishers, categories, and subjects
- Physical book inventory
- User accounts and profiles
- Borrowing and reservation records
- Digital book information
- Audiobook information
- User-submitted books and articles
- Chat messages
- Administrative and operational records

MongoDB provides the main data storage layer for the application.

## 7. Search Architecture

Elasticsearch is integrated as the search engine.

It provides advanced search capabilities for library resources and digital content.

### Search Capabilities

- Full-text search across book content
- Searching digital library resources
- Filtering by categories
- Filtering by language
- Filtering by subjects
- Searching across relevant library content

Elasticsearch is used as a dedicated search component alongside MongoDB.

## 8. Real-Time Communication Architecture

The platform uses WebSocket-based communication through WebSocket or Socket.IO technology.

The real-time communication layer supports direct communication between users.

### Main Capabilities

- Private messaging
- Dedicated chat rooms
- Real-time message exchange
- Persistent message storage in MongoDB

This architecture enables interactive communication without requiring users to repeatedly refresh the application.

## 9. File Storage Architecture

The platform uses server-side file storage for uploaded digital resources.

### Supported File Categories

- Electronic book files
- Audiobook files
- Book cover images
- Supplementary attachments

### File Management

The file management component handles uploads and applies restrictions based on file size and supported file types.

Files are stored on the server, while relevant application information is managed through the backend.

## 10. Authentication and Session Management

The backend provides authentication and session management capabilities.

These components are responsible for handling user authentication and maintaining user sessions during application usage.

Authentication is integrated into the backend API architecture and used by the frontend for protected application functionality.

## 11. Progressive Web App Architecture

The frontend supports Progressive Web App capabilities.

The PWA implementation provides an installable application experience on supported mobile and desktop environments.

### PWA Capabilities

- Installable application experience
- Responsive mobile interface
- Mobile-friendly navigation
- Push notification support

## 12. Multilingual and Theme Architecture

The application supports multiple languages and provides configurable visual themes.

### Interface Capabilities

- Multilingual user interface
- Dark theme
- Light theme
- Responsive layouts

These capabilities make the platform adaptable to different user preferences and devices.

## 13. External Integration

The backend exposes RESTful APIs that can be used by external applications.

This provides an integration point for additional applications and services without requiring them to directly access the internal database.

## 14. Development and Implementation

The platform was independently developed, including:

- Backend architecture and implementation
- Database design
- API development
- Elasticsearch integration
- Real-time communication implementation
- File management implementation
- React frontend development
- HTML dashboard template adaptation and conversion to React
- Integration of application components

## 15. Project Status

The platform is completed and has been used in a real-world environment.