# Overview

BetAnalyzer is an AI-powered sports betting prediction web application that helps users make informed betting decisions through match analysis, AI predictions, chat assistance, and OCR betting slip analysis. The application combines modern web technologies with AI services to provide comprehensive sports betting analytics and predictions.

**Current Status**: Fully operational sports betting prediction app running on port 5000 with complete user authentication, database operations, and graceful API error handling.

# Recent Changes (August 6, 2025)

✓ Fixed critical Drizzle ORM schema errors (boolean/datetime type issues)
✓ Resolved authentication system with proper email-based login
✓ Added missing TypeScript definitions for better-sqlite3 and multer
✓ Configured OpenAI service with proper API key handling and quota error messaging
✓ Fixed database query building issues and storage layer
✓ Resolved DOM validation warnings in navigation component
✓ Improved error handling for API quota limitations

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript for type safety and modern development patterns
- **Styling**: TailwindCSS with CSS variables for theming and shadcn/ui component library for consistent UI components
- **Routing**: Wouter for client-side routing with protected routes
- **State Management**: TanStack Query (React Query) for server state management and caching
- **Build Tool**: Vite for fast development and optimized production builds
- **Forms**: React Hook Form with Zod validation for type-safe form handling

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules for modern JavaScript features
- **Authentication**: Passport.js with local strategy, session-based authentication using express-session
- **Password Security**: Node.js crypto module with scrypt for secure password hashing
- **File Uploads**: Multer middleware for handling file uploads with size and type restrictions
- **API Design**: RESTful API endpoints with consistent error handling and logging middleware

## Database Design
- **Primary Database**: SQLite with better-sqlite3 driver for Replit compatibility
- **ORM**: Drizzle ORM with schema-first approach and type-safe queries
- **Migration Strategy**: Drizzle Kit for database migrations and schema management
- **Schema Structure**: 
  - Users table with authentication and statistics tracking
  - Matches table for storing football match data with API integration
  - Predictions table linking users to match predictions with outcome tracking
  - File uploads table for OCR document management
  - Chat messages table for AI conversation history
- **Session Storage**: In-memory store for development, configurable for production scaling

## Authentication & Security
- **Strategy**: Session-based authentication with secure password hashing
- **Password Security**: Scrypt-based hashing with random salt generation
- **Session Management**: Express-session with configurable store backend
- **Route Protection**: Protected route components preventing unauthorized access
- **Input Validation**: Zod schemas for runtime type checking and validation

## AI Integration Architecture
- **Primary AI Service**: OpenAI GPT-3.5-turbo for match predictions and chat functionality
- **OCR Processing**: Tesseract.js for client-side text extraction from betting slips
- **Prediction Logic**: AI-powered analysis considering team form, home advantage, and historical data
- **Chat Interface**: Real-time AI assistant for betting advice and match analysis

## File Upload & Processing
- **Upload Handling**: Multer with disk storage and file type validation
- **Supported Formats**: Images (JPEG, PNG, GIF, BMP) and PDF documents
- **Processing Pipeline**: File upload → OCR text extraction → AI analysis → Result storage
- **Storage Strategy**: Local filesystem with configurable upload directory

## External Service Integration
- **Sports Data**: API-Football as primary source with Football-Data.org as fallback
- **AI Services**: OpenAI API for natural language processing and predictions
- **Database Hosting**: Configurable for Neon Database (PostgreSQL) or local SQLite

## Development & Deployment
- **Development Server**: Vite dev server with HMR and Express API integration
- **Build Process**: Vite for frontend bundling, esbuild for backend compilation
- **Environment Configuration**: Environment variables for API keys and database connections
- **Code Quality**: TypeScript strict mode, consistent linting, and type safety throughout

# External Dependencies

## Core Framework Dependencies
- **React 18**: Frontend framework with hooks and modern patterns
- **Express.js**: Backend web framework for Node.js
- **TypeScript**: Type safety across frontend and backend
- **Vite**: Build tool and development server

## Database & ORM
- **better-sqlite3**: SQLite database driver optimized for Node.js
- **drizzle-orm**: Type-safe ORM with schema-first approach
- **drizzle-kit**: Database migration and schema management tool
- **@neondatabase/serverless**: Neon Database connector for PostgreSQL option

## Authentication & Security
- **passport**: Authentication middleware with strategy support
- **passport-local**: Local username/password authentication strategy
- **express-session**: Session management middleware
- **connect-pg-simple**: PostgreSQL session store for production scaling

## UI Components & Styling
- **@radix-ui/***: Comprehensive UI component primitives for accessibility
- **tailwindcss**: Utility-first CSS framework
- **lucide-react**: Icon library with React components
- **class-variance-authority**: Utility for component variant styling

## State Management & Data Fetching
- **@tanstack/react-query**: Server state management and caching
- **wouter**: Lightweight client-side routing
- **react-hook-form**: Form state management with validation
- **@hookform/resolvers**: Form validation resolvers

## AI & External Services
- **openai**: OpenAI API client for GPT-3.5-turbo integration
- **tesseract.js**: OCR text extraction from images

## File Handling
- **multer**: Multipart form data handling for file uploads
- **better-sqlite3**: Binary data storage in SQLite

## Validation & Schema
- **zod**: Runtime type checking and validation
- **drizzle-zod**: Integration between Drizzle ORM and Zod validation

## Development Tools
- **tsx**: TypeScript execution for development
- **esbuild**: Fast JavaScript/TypeScript bundler for production
- **@replit/vite-plugin-runtime-error-modal**: Development error handling