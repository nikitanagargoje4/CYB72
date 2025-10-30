# Cybaem Tech - Corporate Website

## Overview
This is the official corporate website for Cybaem Tech, a technology solutions company. The website is built with React, TypeScript, and Vite, featuring a modern UI with Tailwind CSS and shadcn/ui components.

## Project Structure
- **Frontend**: React 18 + TypeScript + Vite
- **UI Framework**: Tailwind CSS + shadcn/ui components
- **Routing**: React Router DOM
- **Forms**: React Hook Form with Zod validation
- **State Management**: TanStack Query (React Query)

## Recent Changes

### October 30, 2025 - SEO-Friendly Slug-Based URLs for Blog Posts
- **URL Structure Improvement**: Implemented slug-based URLs for better SEO and user experience
  - New URL format: `/blog/:type/:slug` (e.g., `/blog/case-study/global-bank-digital-transformation`)
  - Old format `/blog/:id` maintained for backward compatibility
- **Backend API Enhancement**:
  - `backend/api/public-blogs.php` now supports fetching posts by slug parameter
  - Maintains backward compatibility with ID-based queries
  - Proper SQL parameter binding for security
- **Frontend Updates**:
  - React Router configured with both `/blog/:type/:slug` and `/blog/:id` routes
  - BlogPost component handles both slug and ID parameters automatically
  - Blog.tsx and Resources.tsx updated to generate slug-based links
  - Fallback to ID if slug is not available
- **Benefits**:
  - SEO-friendly URLs that include post type and readable title
  - Better user experience with descriptive URLs
  - Backward compatibility ensures existing bookmarks and links continue to work
  - Proper URL encoding handles slugs with spaces or special characters

### October 14, 2025 - Admin Dashboard Blog Creation Fully Functional
- **Backend API Integration Complete**: Admin dashboard now fully integrated with cPanel MySQL database
  - ContentEditor component updated to save blog posts directly to database via API
  - All CRUD operations (Create, Read, Update, Delete) working with real database
  - Toast notifications display on successful post creation/update
  - Form data persists to `blog_posts` table in cPanel database
- **Database Initialization**: Successfully initialized cPanel database with all required tables
  - admin_users table with default credentials (admin/admin123)
  - blog_posts table ready for content management
  - media_library table for media assets
- **Image Upload Feature**: Added file browse/upload functionality for featured images
  - Upload button next to Featured Image URL field
  - Direct file upload to backend server (stored in /backend/uploads/)
  - Image preview after upload
  - Supports all image formats (jpg, png, gif, webp, etc.)
  - Loading state with spinner during upload
  - Error handling with user-friendly notifications
  - Can still use URL input for external images
- **Content List Display Enhancement**: Updated "All Content" table with professional image display
  - Featured image thumbnails (96x96px) displayed on the left of each post
  - Proper layout with image, post details, and action buttons
  - Image placeholder icon for posts without images
  - Fallback handling for broken image URLs
  - Line-clamped excerpt text for better readability
  - Professional card-based layout with hover effects
- **Features Working**:
  - Create new blog posts with title, excerpt, content, status, type, author, date, and featured image
  - Upload images directly from computer with browse button
  - View all posts with featured image thumbnails in organized table
  - Edit existing posts loaded from database
  - Delete posts with confirmation dialog
  - Real-time updates with React Query integration
  - Success/error notifications for all operations

### October 13, 2025 - External cPanel MySQL Database Integration
- **Database Setup**: Successfully connected PHP backend to external cPanel-hosted MySQL database
  - Database Server: 82.25.105.94 (cPanel MySQL)
  - Database Name: cybaemtech_CYB_db
  - Connection secured via Replit Secrets (DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD)
- **Schema Implementation**: Created and imported complete database schema via `backend/schema.sql`
  - admin_users table for authentication (bcrypt password hashing)
  - blog_posts table for content management
  - media_library table for media assets
  - Default admin account: admin/admin123
- **Backend Configuration**: 
  - Modified `backend/config/database.php` to use MySQL PDO with external database connection
  - Updated `backend/config/init_db.php` with MySQL-compatible syntax for schema creation
  - Created `backend/api/auth.php` for secure authentication with database integration
  - Created `backend/api/blogs.php` for blog management API endpoints
- **PHP Workflow**: Configured PHP development server on port 8000 (`php -S 0.0.0.0:8000 -t backend`)
- **Security**: All database credentials stored as environment variables, ensuring secure deployment

### October 13, 2025 - Admin Dashboard Implementation
- **Admin Dashboard Created**: Built a complete CMS-style admin dashboard for managing blog content and media
- **Admin Features**:
  - Secure admin login at `/admin/login` with protected routes
  - Dashboard overview with stats (total articles, views, authors)
  - Blog/content management (create, edit, delete posts)
  - Media library for managing images
  - Settings page with security documentation
- **Authentication**: Client-side authentication with environment variable support (VITE_ADMIN_USERNAME, VITE_ADMIN_PASSWORD)
- **File Structure**: All admin code isolated in `src/admin/` directory (components, pages, layouts, contexts)
- **Data Storage**: Uses browser localStorage for development/demo purposes
- **Security Notice**: Includes comprehensive documentation about security limitations and production requirements
- **Default Credentials**: admin/admin123 (configurable via environment variables)

### October 3, 2025
- **Project Import Complete**: Successfully imported and configured fresh GitHub clone in Replit environment
- **Dependencies**: Installed all npm dependencies (475 packages)
- **Environment Setup**: 
  - Vite configuration verified with proper settings: host 0.0.0.0, port 5000, allowedHosts: true for Replit proxy
  - Frontend workflow configured and running successfully
  - Development server verified working with Vite HMR
- **Deployment Configuration**: 
  - Deployment target: autoscale (stateless web application)
  - Build command: `npm run build`
  - Run command: `npx vite preview --host 0.0.0.0 --port 5000`
- **Testing**: Website verified loading correctly through Replit proxy - homepage displays with full navigation, hero section, certifications badges, and all UI elements functional
- **Backend Note**: contact-backend.js file exists for email functionality but is optional - requires SMTP environment variables if used
- **UI/UX Improvements**:
  - Reduced vertical spacing across all home page sections by ~40% for more compact, professional layout
  - Added new "Services We Provide" carousel section with 4-card layout and navigation
  - All section titles redesigned with consistent styling (split white/primary color, blue underline)
  - Carousel features: displays 4 service cards per view, moves 4 cards at a time, includes navigation arrows and slide indicators

## Development Setup
The project runs on port 5000 in development mode. The Vite dev server is configured to work with Replit's proxy system.

### Commands
- `npm run dev` - Start development server on port 5000
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Key Features
- Multi-page application with routing
- Interactive service carousel showcasing 8 core services with 4-card carousel navigation
- Contact form with captcha validation
- Blog section
- **Admin Dashboard** (NEW):
  - Secure admin login at `/admin/login`
  - Content management system for blogs
  - Media library for image management
  - Dashboard analytics and stats
  - Settings and configuration
- Service pages (Cloud Solutions, Cybersecurity, AI/Data Analytics, etc.)
- Industries section
- Careers and company information pages
- SEO optimized with React Helmet
- Responsive design with modern card animations and hover effects

## Technical Details
- The contact form currently submits to an external PHP endpoint at cybaemtech.com
- Backend contact service (contact-backend.js) available but not currently used - configured with environment variables for security
- Uses Google Analytics integration
- Implements React Helmet for SEO
- Features animated backgrounds and modern UI components
- Dark theme with gradient backgrounds
- **Admin Dashboard**:
  - Built with React + TypeScript
  - Uses Context API for authentication state
  - Protected routes with authentication checks
  - **Database Integration**: Admin authentication now uses external cPanel MySQL database
  - API endpoints at `/api/auth.php` and `/api/blogs.php` for data persistence
  - Fully responsive UI matching shadcn/ui design system
  - See `src/admin/README.md` for detailed documentation

## Deployment
The project is configured for Replit deployment using:
- Build command: `npm run build`
- Run command: `npx vite preview --host 0.0.0.0 --port 5000`
- Deployment target: autoscale (stateless web application)
