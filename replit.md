# Overview

This is a video chat application built as a modern full-stack web application. The project enables users to connect with random partners for video conversations, similar to Omegle or Chatroulette. The application features real-time video communication using WebRTC, WebSocket signaling for connection management, and a polished UI built with React and Tailwind CSS.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The client-side is built as a single-page application using React with TypeScript. The architecture follows a component-based design pattern with clear separation of concerns:

- **Component Structure**: Uses a modular component system with reusable UI components from shadcn/ui library
- **State Management**: Leverages React hooks for local state management with custom hooks for WebRTC and WebSocket functionality
- **Routing**: Implements client-side routing using Wouter library for lightweight routing
- **Styling**: Uses Tailwind CSS with a custom design system featuring gradient themes and glass morphism effects
- **Build System**: Vite serves as the build tool and development server with hot module replacement

## Backend Architecture

The server follows an Express.js-based REST API architecture with WebSocket support:

- **HTTP Server**: Express.js handles HTTP requests and serves the built React application
- **WebSocket Server**: Implements real-time communication for video chat signaling using the `ws` library
- **Connection Management**: Manages user pairing, connection states, and signaling between video chat partners
- **Development Setup**: Integrates Vite middleware for seamless development experience

## Data Storage Solutions

The application uses a hybrid storage approach:

- **In-Memory Storage**: Implements a memory-based storage system for user sessions and temporary data during development
- **Database Schema**: Defines PostgreSQL schema using Drizzle ORM with user authentication tables
- **Database Configuration**: Configured for PostgreSQL with Neon serverless database support
- **Migration System**: Uses Drizzle Kit for database schema migrations and management

## Authentication and Authorization

While the schema includes user authentication infrastructure, the current implementation focuses on anonymous video chat sessions:

- **User Schema**: Defines users table with username and password fields for future authentication features
- **Session Management**: Manages anonymous user sessions through WebSocket connections
- **Security**: Implements basic connection validation and user pairing logic

## External Dependencies

### Core Libraries
- **@neondatabase/serverless**: Serverless PostgreSQL database connection
- **drizzle-orm**: Type-safe ORM for database operations
- **@tanstack/react-query**: Data fetching and caching for React
- **ws**: WebSocket implementation for real-time communication

### UI Framework
- **@radix-ui/***: Headless UI primitives for accessible components
- **tailwindcss**: Utility-first CSS framework
- **class-variance-authority**: Component variant management
- **lucide-react**: Icon library

### Development Tools
- **vite**: Build tool and development server
- **typescript**: Type safety and development experience
- **@replit/vite-plugin-***: Replit-specific development enhancements

### WebRTC and Media
- The application relies on browser WebRTC APIs for peer-to-peer video communication
- Uses STUN servers (Google's public STUN servers) for NAT traversal
- Implements custom hooks for managing media streams and peer connections