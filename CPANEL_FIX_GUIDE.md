# cPanel Database Connection Fix Guide

## Problem Summary
When deployed to cPanel, the blog post pages were showing "No sections available" because:
1. The PHP backend couldn't connect to the database (missing environment variables)
2. PHP errors were returning HTML instead of JSON, causing "Unexpected token '<'" errors
3. The frontend couldn't parse the HTML error as JSON

## Solution Applied
We've implemented three layers of fixes:

### 1. Backend API (`backend/api/public-blogs.php`)
- ✅ Added comprehensive error handling to ALWAYS return valid JSON
- ✅ Wrapped all database operations in try/catch blocks
- ✅ Prevented HTML errors from showing (returns JSON errors instead)
- ✅ Supports both `id` and `slug` parameters

### 2. Database Configuration (`backend/config/database.php`)
- ✅ Added support for `.env` file (easier for cPanel)
- ✅ Automatically loads database credentials from `.env` file if it exists
- ✅ Falls back to environment variables (for Replit)

### 3. Frontend Error Handling (`src/components/BlogPost.tsx`)
- ✅ Improved JSON parsing with better error messages
- ✅ Shows clear error if database is not configured
- ✅ Logs response text for debugging

## Deployment Steps for cPanel

### Step 1: Create Database Configuration File
1. In your cPanel file manager, navigate to the `backend` directory
2. Rename `backend/.env.cpanel` to `backend/.env`
3. The file should contain:
   ```
   DB_HOST=82.25.105.94
   DB_NAME=cybaemtech_CYB_db
   DB_USER=cybaemtech_CYB_db
   DB_PASSWORD=Cybaem@2025
   DB_PORT=3306
   ```

### Step 2: Upload Updated Files
Upload these updated files to your cPanel:
- `backend/api/public-blogs.php` - Fixed API with error handling
- `backend/config/database.php` - Updated database config with .env support
- `backend/.env` - Database credentials (from .env.cpanel)
- `src/components/BlogPost.tsx` - Improved error handling (if rebuilding frontend)

### Step 3: Test the Fix
1. Visit: https://www.cybaemtech.com/blog/case-study/9
2. The case study should now load properly
3. If you see an error, check the browser console for the specific error message

### Step 4: Build and Upload Frontend (if needed)
If you updated the frontend code:
```bash
npm run build
```
Then upload the `dist` folder to your cPanel public_html directory.

## Alternative: Set Environment Variables in cPanel
If you prefer not to use a `.env` file:

1. Log into cPanel
2. Go to "Setup PHP" or "Select PHP Version"
3. Click on "Switch To PHP Options" or "Options"
4. Add these environment variables:
   - `DB_HOST` = `82.25.105.94`
   - `DB_NAME` = `cybaemtech_CYB_db`
   - `DB_USER` = `cybaemtech_CYB_db`
   - `DB_PASSWORD` = `Cybaem@2025`
   - `DB_PORT` = `3306`

## Troubleshooting

### Issue: Still seeing "No sections available"
**Solution:** Check browser console for error message. It will now show a clear error like:
- "Database error" - Database credentials are wrong or database is unavailable
- "Post not found" - The post doesn't exist in the database
- "Invalid response from server" - PHP file has syntax error

### Issue: Database connection error
**Solution:** 
1. Verify database credentials are correct
2. Ensure your cPanel hosting allows remote MySQL connections to 82.25.105.94
3. Check if the database user has proper permissions
4. Try connecting from cPanel's phpMyAdmin to test credentials

### Issue: Frontend still crashes
**Solution:**
1. Clear browser cache
2. Rebuild frontend: `npm run build`
3. Re-upload `dist` folder to cPanel

## Security Note
⚠️ **Important:** Never commit the `.env` file to Git. It contains sensitive credentials.

The `.env.cpanel` file is a template. Always rename it to `.env` on your server.

## Testing Locally on Replit
The code works on both Replit and cPanel:
- **Replit:** Uses environment variables (set in Secrets)
- **cPanel:** Uses `.env` file in backend directory

No code changes needed when switching between environments!
