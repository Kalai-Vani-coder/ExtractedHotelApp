# Smart Concierge Hotel Management System

## Overview

Smart Concierge is a modern hotel request management system that facilitates communication between guests and hotel staff. The application enables guests to submit service requests (room service, maintenance, concierge services) and allows staff to efficiently manage and respond to these requests. The system integrates AI-powered features for request categorization, priority assessment, and response suggestions to enhance service quality and operational efficiency.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Styling**: Tailwind CSS with custom design system using shadcn/ui components
- **State Management**: TanStack React Query for server state management
- **Routing**: Wouter for lightweight client-side routing
- **Real-time Communication**: WebSocket integration for live updates
- **Form Handling**: React Hook Form with Zod validation

The frontend follows a component-based architecture with two main views:
- Guest Dashboard: For submitting and tracking requests
- Staff Dashboard: For managing and responding to requests

### Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **API Design**: RESTful API with WebSocket support for real-time features
- **Request Processing**: In-memory storage with interfaces designed for easy database migration
- **Real-time Updates**: WebSocket server for broadcasting request updates and notifications

### Data Storage Solutions
- **Current**: In-memory storage implementation using Maps for development
- **Database Schema**: Designed with Drizzle ORM for PostgreSQL migration
- **Tables**: Users, requests, messages, and staff with proper relationships
- **Migration Ready**: Drizzle configuration prepared for PostgreSQL deployment

### Authentication and Authorization
- **Session Management**: Prepared infrastructure using connect-pg-simple for PostgreSQL sessions
- **User Management**: Basic user schema with username/password authentication
- **Role-based Access**: Separate interfaces for guests and staff members

### External Service Integrations
- **AI Services**: OpenAI GPT-5 integration for:
  - Automatic request categorization and priority assessment
  - Response suggestion generation for staff
  - Pattern analysis for operational insights
- **Database**: Neon PostgreSQL serverless database integration
- **Development Tools**: Replit-specific plugins for enhanced development experience

### Key Design Patterns
- **Repository Pattern**: Storage interface abstraction allows switching between in-memory and database implementations
- **Real-time Architecture**: WebSocket connections maintain live synchronization between clients
- **Component Composition**: Reusable UI components with consistent design system
- **Type Safety**: End-to-end TypeScript with shared schemas between frontend and backend
- **Progressive Enhancement**: Base functionality works without AI features, with intelligent enhancements

## External Dependencies

### Core Infrastructure
- **Neon Database**: PostgreSQL serverless database for production data storage
- **OpenAI API**: GPT-5 model for intelligent request processing and staff assistance

### Development and Build Tools
- **Vite**: Frontend build tool and development server
- **Drizzle ORM**: Type-safe database operations and migrations
- **TypeScript**: Language runtime and type checking
- **Tailwind CSS**: Utility-first CSS framework

### UI and Interaction Libraries
- **Radix UI**: Accessible component primitives for form controls and overlays
- **TanStack React Query**: Server state management and caching
- **React Hook Form**: Form state management and validation
- **Wouter**: Lightweight routing solution

### Communication and Real-time Features
- **WebSocket (ws)**: Real-time bidirectional communication
- **Express.js**: HTTP server and API routing
- **CORS and Session Management**: Request handling and user sessions