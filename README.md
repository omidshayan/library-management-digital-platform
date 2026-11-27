# Library Management & Digital Library Platform

A full-stack library management and digital content platform combining physical book lending, digital books, audiobooks, user-generated content, advanced search, and real-time communication.

## Overview

The Library Management & Digital Library Platform is a comprehensive web-based system designed to bring traditional library operations and digital content services together.

It provides tools for managing physical books and lending processes, accessing electronic books and audiobooks, user interaction, content contributions, and library administration through a unified platform.

The application is built with a modern JavaScript technology stack, featuring a React-based Single Page Application (SPA), a modular Node.js backend, MongoDB, and Elasticsearch.

The project is completed and has been used in a real-world environment.

## Key Features

### 1. Book Management

- Comprehensive book registration and catalog management
- Detailed bibliographic information, including title, authors, translators, publishers, ISBN, publication year, and other metadata
- Book categorization and subject management
- Language-based classification
- Book cover images and supplementary attachments
- Physical inventory and copy management
- Book location information, including shelves and sections

### 2. Physical Library Management

- Physical book reservation and borrowing requests
- Librarian approval or rejection of requests
- Book handover and return registration
- Borrowing history for users
- Loan extension functionality
- Return deadline tracking
- Late return calculation
- Notifications for approaching return deadlines

### 3. Digital Library

- Online access to electronic books
- PDF book viewing and downloading
- Digital content management
- User access to available digital resources

### 4. Audiobook Platform

- Audiobook uploading and management
- Online audiobook playback
- Audiobook downloads
- Integration of audio content into the digital library

### 5. User Accounts and Contributions

- User registration and authentication
- Dedicated user panels
- User-submitted books
- User-submitted articles and written content
- Content review and approval by administrators
- Editing or rejecting submitted content
- Tracking content submitters and submission dates
- Notifications about content approval or rejection

### 6. Real-Time Communication

- Private messaging between users
- Dedicated chat rooms
- Real-time message exchange
- Persistent message storage

### 7. Advanced Search with Elasticsearch

Elasticsearch is integrated to provide advanced search capabilities across the library platform.

- Full-text search across book content
- Search within digital library content
- Filtering by categories, languages, and subjects
- Search across library resources and content

### 8. Administration and Reporting

- Administrative dashboard
- Book category and subject management
- Reports for available books
- Reports for borrowed books
- Library inventory overview

### 9. Notifications

- Mobile push notifications
- Upcoming book return reminders
- Content submission status notifications

### 10. User Interface and Experience

- Responsive design for desktop and mobile devices
- React-based Single Page Application
- Progressive Web App (PWA)
- Installable mobile experience
- Material UI
- Multilingual interface
- Dark and light themes

## Technology Stack

| Layer | Technologies |
|---|---|
| Backend | Node.js, Express.js |
| Frontend | React.js |
| Database | MongoDB |
| Search Engine | Elasticsearch |
| UI Framework | Material UI |
| API | REST API |
| Real-Time Communication | WebSocket / Socket.IO |
| Application Architecture | SPA |
| Mobile Experience | PWA |

## Architecture

The platform follows a separated frontend and backend architecture.

**Backend**
- Modular Node.js and Express.js application
- RESTful API endpoints
- Authentication and session management
- MongoDB data management
- Elasticsearch integration
- Real-time communication
- File upload and storage management

**Frontend**
- React.js application
- Material UI components
- Single Page Application architecture
- Responsive user interface
- Multilingual support
- Dark and light themes
- Progressive Web App capabilities

The backend API is also designed to support integration with other applications.

## File Management

The platform supports server-side storage and management of:

- Digital book files
- Audiobook files
- Book cover images
- Supplementary attachments

File upload restrictions include file size and file type limitations.

## Development

The platform was independently developed, with responsibility for its backend architecture, database design, API development, frontend implementation, application features, and system integration.

The initial dashboard UI was based on a pre-built HTML template, which was adapted and converted into a React application.

The remaining application development and integration work was carried out independently.

## Project Status

**Completed — Used in a Real-World Environment**

## Repository Structure

The repository documentation is organized as follows:

```text
library-management-digital-platform/
├── README.md
├── screenshots/
└── docs/
    ├── architecture.md
    └── features.md
```

## License

No open-source license has been specified for this repository.