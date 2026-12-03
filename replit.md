# AgroSense AI - Smart Farming Platform

## Overview

AgroSense AI is a comprehensive agricultural platform designed to empower farmers with modern technology. The application provides AI-powered crop management, real-time environmental monitoring, disease detection through image analysis, an e-commerce marketplace for agricultural products, and direct farmer-to-buyer connections. The platform focuses on accessibility for farmers who need clear, actionable information in the field, with support for multiple languages and voice assistance.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Framework & Build System**
- React 18 with TypeScript for type-safe component development
- Vite as the build tool and development server, providing fast HMR and optimized production builds
- Wouter for client-side routing (lightweight alternative to React Router)
- Path aliases configured for clean imports (@/, @shared/, @assets/)

**UI Component System**
- shadcn/ui component library ("new-york" style) with Radix UI primitives
- Tailwind CSS for utility-first styling with custom design tokens
- Material Design principles adapted for agricultural use cases
- Typography: Roboto for headers/navigation, Inter for body text
- Responsive spacing system using consistent Tailwind units (2, 4, 6, 8)
- Custom color system with HSL variables supporting light/dark modes
- Component variants using class-variance-authority for consistent styling

**State Management**
- TanStack Query (React Query) for server state management and caching
- Query client configured with infinite stale time and disabled refetching
- Custom query functions with built-in error handling and 401 unauthorized detection
- Form state managed with React Hook Form + Zod validation

**Key Features Implementation**
- Dashboard with real-time environmental metrics (soil moisture, temperature, humidity, rainfall)
- Field management with satellite map visualization (Google Maps API integration)
- **Soil Analysis dashboard with GPS-based NDVI satellite analysis and crop recommendations**
- Disease scanner using image upload and AI analysis (OpenAI integration)
- E-commerce shop for agricultural products with search and filtering
- Marketplace for direct farmer-to-buyer crop listings
- Price forecast visualization with historical and predicted data (Recharts)
- Irrigation activity tracking with stage-based progress
- Notification system with severity-based categorization
- Multi-language support (English, Tamil, Telugu, Hindi)
- Voice assistant interface (UI implemented, backend integration pending)

### Backend Architecture

**Server Framework**
- Express.js with TypeScript running on Node.js
- ESM module system throughout the codebase
- Custom request logging middleware with duration tracking
- Raw body preservation for webhook validation

**Authentication & Session Management**
- OpenID Connect (OIDC) integration with Replit Auth
- Passport.js strategy for authentication flow
- Express sessions with PostgreSQL-backed session store
- Session TTL: 7 days with secure, httpOnly cookies
- Token refresh mechanism with automatic session updates
- Protected routes using isAuthenticated middleware

**API Design**
- RESTful API structure with /api prefix
- Zod schema validation for all request payloads
- Standardized error handling with fromZodError formatting
- Response logging for debugging (truncated to 80 characters)

**Business Logic Organization**
- Storage layer abstraction (IStorage interface) for database operations
- Separation of concerns: routes.ts for endpoints, storage.ts for data access
- Type-safe operations using shared schema definitions

**Key API Endpoints**
- Authentication: /api/auth/user, /api/login, /api/callback, /api/logout
- Fields: CRUD operations for farmer land management
- Environmental data: Real-time and historical sensor readings
- **Soil Analysis: POST /api/soil-analysis/analyze (spawns Python NDVI script), GET /api/soil-analysis/field/:fieldId**
- Products: E-commerce inventory with search/filter capabilities
- Orders: Transaction management with line items
- Marketplace: Farmer crop listings with geolocation
- Disease scans: Image analysis with AI-powered disease detection
- Notifications: Alert system with read/unread status
- Irrigation activities: Stage-based farming progress tracking
- Crop prices: Historical data and forecasting

### Database Architecture

**ORM & Database Client**
- Drizzle ORM with Neon serverless PostgreSQL driver
- WebSocket connections for low-latency database operations
- Schema-first approach with TypeScript type inference
- Migration system using drizzle-kit

**Schema Design**

*Core Tables*:
- `users`: Authentication and profile data with role-based access (farmer/buyer/admin), geolocation support
- `sessions`: OIDC session storage with expiration indexing
- `fields`: Farmer land parcels with area, coordinates, soil/crop types
- `environmental_data`: Time-series sensor readings (moisture, temperature, humidity, rainfall)
- **`soil_analysis`: GPS-based NDVI analysis results with vegetation indices, soil health scores, moisture levels, and crop recommendations**
- `products`: E-commerce inventory with category, pricing, stock management
- `orders` + `order_items`: Transaction records with line-item details
- `marketplace_listings`: Direct farmer crop offerings with pricing and quantity
- `disease_scans`: AI-analyzed plant images with confidence scores and recommendations
- `notifications`: Alert system with type, severity, and read status
- `irrigation_activities`: Stage-based farming tasks (preparation, planting, growth, harvest)
- `crop_prices`: Historical and forecasted pricing data with market information

*Key Design Patterns*:
- UUID primary keys using PostgreSQL gen_random_uuid()
- Timestamp tracking (createdAt, updatedAt) on relevant tables
- JSON fields for flexible metadata storage
- Decimal types for precise financial calculations
- Real types for geospatial coordinates
- Foreign key relationships with userId for data isolation
- Indexes on frequently queried fields (session expiration)

**Data Access Patterns**
- Repository pattern through storage interface
- Drizzle query builder for type-safe SQL generation
- Support for filtering, ordering, and limiting results
- Relational queries using Drizzle relations

## External Dependencies

### Third-Party Services

**AI & Machine Learning**
- OpenAI API for disease detection and crop analysis (optional, requires OPENAI_API_KEY)
- Image processing and analysis for plant disease identification

**Authentication**
- Replit OIDC provider for user authentication
- Issuer URL: process.env.ISSUER_URL (defaults to https://replit.com/oidc)
- Client credentials managed through environment variables

**Mapping & Geolocation**
- Google Maps JavaScript API for satellite field visualization
- Requires VITE_GOOGLE_API_KEY environment variable
- Features: satellite view, markers, map controls

**Cloud Storage**
- Uppy file uploader with AWS S3 integration (@uppy/aws-s3)
- Dashboard component for multi-file uploads
- Support for image uploads in disease scanner

### Database & Infrastructure

**Primary Database**
- Neon serverless PostgreSQL
- Connection via DATABASE_URL environment variable
- WebSocket support for real-time queries
- Managed connection pooling

**Session Storage**
- PostgreSQL-backed sessions using connect-pg-simple
- Automatic table creation disabled (managed via migrations)
- Custom session table schema

### Development Tools

**Replit-Specific Integrations**
- Vite plugin for runtime error modal
- Cartographer plugin for code exploration
- Dev banner for development environment indication
- Conditional loading based on REPL_ID environment variable

**Python Runtime**
- Python 3.11 installed for soil analysis feature
- Subprocess spawning for NDVI calculations
- 30-second timeout with error handling for process management
- Deterministic SHA256-based NDVI simulation for consistent results

**Required Environment Variables**
- DATABASE_URL: PostgreSQL connection string
- SESSION_SECRET: Express session encryption key
- REPL_ID: Replit workspace identifier
- ISSUER_URL: OIDC authentication provider URL
- OPENAI_API_KEY: OpenAI API key for AI disease detection (must start with "sk-" or "sk-proj-")
- VITE_GOOGLE_API_KEY: Google Maps API key for satellite imagery (starts with "AIza")

### Frontend Libraries

**UI Components**
- @radix-ui/* primitives for accessible component foundations
- shadcn/ui pre-built components with customization
- lucide-react for consistent iconography
- recharts for data visualization (price forecasts, analytics)

**Utilities**
- clsx + tailwind-merge for className composition
- cmdk for command palette functionality
- date-fns for date formatting (implied by typical usage)
- nanoid for unique identifier generation

**Forms & Validation**
- react-hook-form for performant form state
- @hookform/resolvers for Zod integration
- zod for runtime type validation
- drizzle-zod for schema-to-Zod conversion