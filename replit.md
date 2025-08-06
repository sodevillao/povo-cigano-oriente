# Overview

This is a mystical tarot reading application built with React, Express, and PostgreSQL. The app provides users with digital tarot card readings using a Brazilian "Baralho Cigano" (Gypsy deck) with 36 cards. Users can perform various types of readings including daily cards, three-card spreads, Celtic cross, and specialized readings for love, work, and health. The application features a freemium subscription model with Stripe integration, user authentication via Replit Auth, and a mystical dark theme with golden accents.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **React 18** with TypeScript for the client-side application
- **Vite** as the build tool and development server with hot module replacement
- **Wouter** for lightweight client-side routing instead of React Router
- **TanStack Query (React Query)** for server state management and API caching
- **Framer Motion** for animations and transitions throughout the UI
- **Tailwind CSS** with custom mystical color palette (purple/golden theme)
- **Shadcn/ui** component library with Radix UI primitives for accessible components

## Backend Architecture
- **Express.js** server with TypeScript and ES modules
- **Session-based authentication** using Replit's OpenID Connect integration
- **RESTful API** design with proper error handling and request logging
- **Middleware pattern** for authentication, request parsing, and error handling
- **Database abstraction layer** with a storage interface pattern for separation of concerns

## Data Storage
- **PostgreSQL** as the primary database using Neon serverless
- **Drizzle ORM** for type-safe database operations and schema management
- **Session storage** in PostgreSQL using connect-pg-simple for persistent user sessions
- **Database schemas** for users, readings, and session management with proper relationships

## Authentication & Authorization
- **Replit Auth integration** using OpenID Connect for seamless authentication in the Replit environment
- **Session management** with secure HTTP-only cookies and CSRF protection
- **User profile management** with automatic user creation/updates from Replit identity
- **Route protection** with authentication middleware for protected endpoints

## External Dependencies

### Payment Processing
- **Stripe** for subscription management and payment processing
- Supports multiple subscription tiers (free, basic, premium)
- Handles recurring billing and subscription lifecycle management

### Database & Infrastructure  
- **Neon Database** for serverless PostgreSQL hosting
- **WebSocket support** for real-time database connections using the ws library

### Development & Deployment
- **Replit** as the primary development and hosting environment
- **Replit-specific plugins** for development tools (cartographer, runtime error overlay)
- **ESBuild** for production server bundling
- **PostCSS with Autoprefixer** for CSS processing

### UI & Animation Libraries
- **Radix UI** primitives for accessible component foundations
- **Class Variance Authority (CVA)** for component variant management
- **Clsx & Tailwind Merge** for conditional CSS class handling
- **React Hook Form** with Zod validation for form management
- **Date-fns** for date manipulation and formatting

### Tarot Card System
- Custom tarot card data structure with 36-card Gypsy deck
- Multiple spread types with different card layouts and interpretations
- Card reversal system with probability-based random selection
- Animated card shuffling and revealing sequences