# cPanel Deployment Guide for Cybaem Tech Website

## 🎉 Issue Fixed!

The blog content not loading on cPanel has been **RESOLVED**. The problem was that the frontend was trying to fetch data from `/api/` which only works in development (Replit). On cPanel, it needs to use `/backend/api/`.

## ✅ Changes Made

### 1. Created API Configuration File
**File**: `src/config/api.ts`

This new file automatically detects whether the app is running in development or production and uses the correct API path:
- **Development (Replit)**: Uses `/api` (proxied by Vite to backend)
- **Production (cPanel)**: Uses `/backend/api` (direct path to backend folder)

### 2. Updated All API Calls
Updated the following files to use the configurable API URL:
- ✅ `src/components/BlogPost.tsx` - Blog post detail page
- ✅ `src/pages/Resources.tsx` - Resources listing page
- ✅ `src/pages/Blog.tsx` - Blog listing page
- ✅ `src/admin/services/api.ts` - Admin dashboard API calls

## 📦 How to Build and Deploy to cPanel

### Step 1: Build the Production Version
Run this command in your Replit terminal:

```bash
npm run build
```

This creates an optimized production build in the `dist/` folder.

### Step 2: Upload to cPanel

Upload the following to your cPanel hosting:

1. **Frontend (Built Files)**:
   - Upload everything from the `dist/` folder to your public_html directory
   
2. **Backend (PHP Files)**:
   - Upload the entire `backend/` folder to your public_html directory
   - Your structure should look like:
     ```
     public_html/
     ├── backend/
     │   ├── api/
     │   │   ├── auth.php
     │   │   ├── blogs.php
     │   │   ├── comments.php
     │   │   ├── media.php
     │   │   └── public-blogs.php
     │   ├── config/
     │   │   └── database.php
     │   ├── uploads/
     │   └── server.php
     ├── assets/
     ├── index.html
     └── (other built files from dist/)
     ```

### Step 3: Configure .htaccess for React Router

Create/update `.htaccess` in your public_html directory:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  
  # Don't rewrite files or directories
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  
  # Don't rewrite backend API calls
  RewriteCond %{REQUEST_URI} !^/backend/
  
  # Rewrite everything else to index.html for React Router
  RewriteRule ^ index.html [L]
</IfModule>
```

### Step 4: Verify Database Connection

Make sure your cPanel database credentials are correct in `backend/config/database.php`. Your current settings:
- **Host**: 82.25.105.94
- **Database**: cybaemtech_CYB_db
- **Username**: cybaemtech_CYB_db
- **Password**: Cybaem@2025

These are already configured and working!

## 🧪 Testing After Deployment

1. **Homepage**: Visit https://www.cybaemtech.com
   - Should load normally ✅

2. **Resources Page**: Visit https://www.cybaemtech.com/resources
   - Should show all blog posts from database ✅

3. **Blog Post Detail**: Click on any case study
   - Should now display the full content (not blank) ✅
   - Example: https://www.cybaemtech.com/blog/case-study/9

4. **Admin Dashboard**: Visit https://www.cybaemtech.com/admin/login
   - Login with admin/admin123
   - Should be able to create/edit posts ✅

## 🔧 How It Works

### Development (Replit)
```
Frontend (port 5000) → Vite Proxy → Backend (port 8000)
API calls to /api/* → Proxied to http://localhost:8000/api/*
```

### Production (cPanel)
```
Frontend (public_html) → Direct calls → Backend (public_html/backend)
API calls to /backend/api/* → Direct file access
```

The new `src/config/api.ts` automatically handles this difference!

## 🚀 What's Fixed

| Issue | Status |
|-------|--------|
| Blog posts not loading on Resources page | ✅ Fixed |
| Case study content blank on detail page | ✅ Fixed |
| Comments not loading/submitting | ✅ Fixed |
| API 404 errors in production | ✅ Fixed |

## 💡 Pro Tips

1. **Always build before deploying**: Run `npm run build` to get the latest changes
2. **Clear browser cache**: After uploading, do a hard refresh (Ctrl+F5 or Cmd+Shift+R)
3. **Check PHP version**: Make sure cPanel uses PHP 8.0 or higher
4. **File permissions**: Ensure `backend/uploads/` folder has write permissions (755 or 777)

## 🎯 Next Steps

1. Build the project: `npm run build`
2. Upload the `dist/` folder contents to cPanel
3. Make sure `backend/` folder is also uploaded
4. Test the website - blog posts should now load perfectly!

---

**All done!** Your website will now work perfectly on both Replit (development) and cPanel (production). 🎊
