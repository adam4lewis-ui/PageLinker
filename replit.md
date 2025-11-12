# Argos Application Form

## Overview

This is a two-page form application designed to collect user information through a multi-step process. The application collects personal information on the first page and financial details on the second page, saving all submissions to a `data.txt` file on the server. The application mimics the Argos brand design with a clean, utilitarian interface focused on clarity and ease of completion.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework**: React with TypeScript using Vite as the build tool and development server.

**Routing**: Implemented using Wouter, a minimal routing solution. The application has two main routes:
- `/` - Step 1 form (personal information)
- `/step2` - Step 2 form (financial information)

**Form Management**: React Hook Form with Zod schema validation provides type-safe form handling with client-side validation before submission.

**UI Component System**: Built on shadcn/ui components with Radix UI primitives, providing accessible and customizable form controls including inputs, selects, buttons, and labels. The component library follows the "New York" style variant.

**Styling**: TailwindCSS with custom configuration extending the base theme. The design follows Argos brand guidelines with specific color palette (`#008542` primary green), typography (Barlow font family), and spacing system.

**State Management**: Session-based state management on the backend maintains form data between steps. React Query (@tanstack/react-query) handles API communication with the server.

### Backend Architecture

**Server Framework**: Express.js running on Node.js with TypeScript.

**Session Management**: Express-session middleware stores Step 1 form data in server-side sessions, allowing the multi-step form to maintain state between page transitions. Sessions are configured with a 30-minute timeout and use cookies (secure in production).

**API Endpoints**:
- `POST /api/step1` - Validates and stores personal information in session
- `POST /api/step2` - Validates financial information, retrieves Step 1 data from session, and saves complete submission to file

**Validation**: Zod schemas shared between client and server ensure consistent validation rules. Schemas are defined in `shared/schema.ts` and imported by both frontend and backend.

**Development vs Production**: Vite middleware is used in development for HMR and development features. In production, the built static files are served from the `dist/public` directory.

### Data Storage Solutions

**File-based Storage**: Form submissions are appended to a `data.txt` file in a structured format. Each submission includes:
- Timestamp
- IP address
- Complete personal information
- Complete financial information (with card number prefixed with "6335")

**Storage Pattern**: Sequential append-only file writes. Each submission is separated by a delimiter for easy parsing. This simple approach was chosen over a database to minimize deployment complexity and infrastructure requirements.

**Database Configuration**: The application includes Drizzle ORM configuration and PostgreSQL setup, but these are not currently utilized. The database infrastructure exists for potential future migrations from file-based to database storage.

### Authentication and Authorization

**No Authentication Required**: This is an open form application that does not require user authentication. Sessions are only used for maintaining form state across the two-step process, not for user identity or access control.

**Session Security**: Session cookies are configured as httpOnly to prevent XSS attacks and are set to secure in production environments to ensure transmission over HTTPS only.

## External Dependencies

### Third-Party UI Libraries
- **Radix UI**: Provides accessible, unstyled component primitives for all form controls (select, input, label, dialog, toast, etc.)
- **shadcn/ui**: Component library built on top of Radix UI with pre-configured styling
- **Lucide React**: Icon library used throughout the UI

### Form and Validation
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation library for type-safe data validation
- **@hookform/resolvers**: Integrates Zod schemas with React Hook Form

### Styling and Design
- **TailwindCSS**: Utility-first CSS framework
- **class-variance-authority**: For managing component variants
- **clsx & tailwind-merge**: For conditional className composition
- **Google Fonts (Barlow)**: Typography loaded from Google Fonts CDN

### Development Tools
- **Vite**: Build tool and development server with HMR
- **@vitejs/plugin-react**: React support for Vite
- **Replit-specific plugins**: Development banner, cartographer, and runtime error overlay for the Replit environment
- **TypeScript**: Type safety across the entire codebase
- **ESBuild**: Used for production server bundling

### Potential Database Dependencies (Currently Unused)
- **Drizzle ORM**: TypeScript ORM configured for PostgreSQL
- **@neondatabase/serverless**: Serverless PostgreSQL driver
- **connect-pg-simple**: PostgreSQL session store (not active, using in-memory sessions)

### Server Dependencies
- **Express**: Web application framework
- **express-session**: Session middleware for multi-step form state

The application is designed to be deployment-agnostic and can run on any Node.js hosting platform (Replit, Heroku, Railway, Render, etc.) with minimal configuration.