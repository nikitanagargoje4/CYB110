# CybaemTech Project

## Overview
This is a full-stack web application for CybaemTech, featuring a React + Vite frontend with TypeScript and shadcn/ui components, and a PHP backend connected to a MySQL database hosted on cPanel.

## Project Status
✅ **Import Complete** - Project successfully migrated to Replit environment (Nov 4, 2025)

## Architecture

### Frontend
- **Framework**: React 18 with Vite
- **Language**: TypeScript
- **UI Components**: shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS
- **Routing**: React Router DOM
- **Port**: 5000

### Backend
- **Language**: PHP 8.2
- **Database**: MySQL (cPanel hosted)
- **Server**: PHP Development Server
- **Port**: 8000

## Database Configuration
Connected to cPanel MySQL database:
- Host: 82.25.105.94
- Database: cybaemtech_CYB_db
- User: cybaemtech_CYB_db
- Port: 3306
- Credentials stored securely in Replit Secrets

## Environment Setup

### Required Secrets (Already Configured)
- `DB_HOST` - Database host IP
- `DB_NAME` - Database name
- `DB_USER` - Database username
- `DB_PASSWORD` - Database password
- `DB_PORT` - Database port (3306)

## Workflows

### Backend Workflow
```bash
cd backend && php -S 0.0.0.0:8000 server.php
```
Status: ✅ Running

### Frontend Workflow
```bash
npm run dev
```
Status: ✅ Running on port 5000

## Recent Changes

### Nov 11, 2025 - Salary and Department Fields Added to Jobs
1. **Database Migration**: Added `salary` and `department` columns to jobs table
   - Created production-safe migration with idempotent checks
   - Added VARCHAR(100) columns with sensible defaults
   - Documentation created in `backend/migrations/README.md`
2. **Backend API**: Updated `backend/api/jobs.php` to handle new fields
   - All GET endpoints (public and admin) now return salary and department
   - POST and PUT operations persist these fields with defaults ("Competitive", "General")
   - Maintains backward compatibility with optional fields
3. **Admin Dashboard**: Enhanced Job Editor form
   - Added salary and department input fields to `/admin/jobs/new` and `/admin/jobs/:id`
   - Form validation and data binding working correctly
   - Professional placeholders guide users on format
4. **Public Careers Page**: Fixed data mapping in `src/pages/Careers.tsx`
   - Corrected department mapping (was incorrectly using job.type)
   - Added salary field with fallback to "Competitive"
   - Both fields now display properly in job listings
5. **Testing**: API verified working correctly via curl tests
6. **Architect Review**: ✅ Approved - Implementation meets objectives with proper security and data integrity

### Nov 11, 2025 - Dynamic Jobs Management System
1. **Database**: Created `jobs` table with fields for title, location, type, experience, description, requirements, responsibilities, and status
2. **Backend API**: Built comprehensive CRUD endpoints at `backend/api/jobs.php`
   - Session-based authentication (matches blogs.php pattern)
   - Field-level security: Public users see only safe fields (id, title, location, type, experience, description, requirements, responsibilities, created_at)
   - Admins see all fields including status and updated_at
   - Public endpoint returns only active jobs; admins can view/filter all statuses
3. **Admin Dashboard**: Added Jobs section with list view and editor
   - `/admin/jobs` - List all jobs with status filtering and quick actions
   - `/admin/jobs/new` - Create new job postings
   - `/admin/jobs/:id` - Edit existing jobs
4. **Public Website**: Updated Careers page to fetch jobs dynamically from database
   - Replaced static JSON data with live API calls
   - Displays only active jobs to public visitors
5. **Security**: Architect-reviewed implementation with proper access control

### Nov 11, 2025 - Author Photo Display Fix
1. Fixed issue where author photos uploaded in admin dashboard weren't displaying on blog pages
2. Updated `backend/api/public-blogs.php` to include `author_photo` column in all SELECT queries
3. Author photos now display correctly when set, with automatic fallback to user icon when not set
4. Tested and verified: API returns author_photo field in JSON response

### Nov 11, 2025 - Database Security Update
1. Updated all database credentials to use environment variables
2. Removed hardcoded credentials from `backend/api/contact.php` for security
3. Verified database connection with environment variables - ✅ Successful
4. All database files now use secure credentials from Replit Secrets
5. Created `backend/test-db-connection.php` for connection testing

### Nov 7, 2025 - Database Connection Verified
1. Installed all npm dependencies (483 packages)
2. Configured database secrets for cPanel MySQL connection
3. Successfully started both frontend and backend workflows
4. **Verified database connectivity** - Successfully connected to cybaemtech_CYB_db
   - MySQL Version: 10.11.14-MariaDB
   - Connection test passed via `/api/test-db.php`
5. All credentials securely stored in Replit Secrets

### Nov 4, 2025 - Initial Import
1. Migrated project from external environment to Replit
2. Set up frontend and backend workflows
3. Configured initial project structure

## User Preferences
- Database: Using external cPanel-hosted MySQL database
- Package Manager: Bun for faster installation

## Next Steps
The project is now fully set up and ready for development. You can:
- Access the frontend at the Replit webview
- Make changes to components in `src/` directory
- Modify backend APIs in `backend/api/` directory
- Add new features or update existing ones
