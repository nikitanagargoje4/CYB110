# 🚀 Complete cPanel Deployment Guide - Fix 401 Login Error

## 🎯 Your Current Issue

**Error:** `POST https://www.cybaemtech.com/backend/api/auth.php?action=login 401 (Unauthorized)`

**What this means:** The admin user doesn't exist in your cPanel production database yet.

**Result:** 
- ❌ Can't login to admin panel
- ❌ Can't publish blogs
- ❌ Resources page is empty

---

## ✅ Complete Fix (3 Simple Steps)

### Step 1: Upload Backend Files

Upload these files to your cPanel `backend` folder:

```
backend/
  ├── config/database.php (updated)
  ├── api/public-blogs.php (updated)
  ├── api/auth.php (existing)
  ├── setup.php (NEW - for admin user creation)
  └── .env (rename from .env.cpanel)
```

**Important:** Make sure `.env` file contains:
```env
DB_HOST=82.25.105.94
DB_NAME=cybaemtech_CYB_db
DB_USER=cybaemtech_CYB_db
DB_PASSWORD=Cybaem@2025
DB_PORT=3306
```

---

### Step 2: Create Admin User (Choose ONE method)

#### ✅ Method A: Automatic Setup (EASIEST - Recommended)

1. **Upload** `backend/setup.php` to cPanel
2. **Visit** in browser: https://www.cybaemtech.com/backend/setup.php
3. **Follow** the on-screen instructions
4. **Delete** `backend/setup.php` for security!

#### ✅ Method B: Manual SQL (Alternative)

1. Login to **cPanel → phpMyAdmin**
2. Select database: `cybaemtech_CYB_db`
3. Click "SQL" tab
4. Paste and run this query:

```sql
INSERT INTO admin_users (username, password, email) 
VALUES (
    'admin', 
    '$2y$12$.jKbAGdJ7xcv79xIFOE.DeDhc4ea.Tmogb6XepaJx6nhfqLoBTDfu', 
    'admin@cybaemtech.com'
)
ON DUPLICATE KEY UPDATE 
    password = '$2y$12$.jKbAGdJ7xcv79xIFOE.DeDhc4ea.Tmogb6XepaJx6nhfqLoBTDfu';
```

5. Click "Go"

---

### Step 3: Upload Frontend Files

Upload the **entire `dist` folder** to your cPanel `public_html` directory:

```
public_html/
  ├── index.html
  └── assets/
      ├── index-B4QfvGG3.js (contains all API fixes)
      ├── index-CUoaAP60.css
      └── [all image files]
```

**Replace all existing files!**

---

## 🎉 After Deployment

### Default Login Credentials:
```
URL: https://www.cybaemtech.com/admin
Username: admin
Password: admin123
```

**⚠️ IMPORTANT: Change this password after first login!**

---

## ✅ Testing Checklist

After deployment, verify everything works:

### 1. Admin Login
- [ ] Visit: https://www.cybaemtech.com/admin
- [ ] Enter username: `admin` password: `admin123`
- [ ] Should login successfully (no 401 error)
- [ ] Should see "All Content" page

### 2. Publish Blog
- [ ] Click "Create New Post" button
- [ ] Fill in title, content, excerpt
- [ ] Select type: "Blog Post" or "Case Study"
- [ ] Click "Publish" button
- [ ] Should see success message

### 3. View Published Blog
- [ ] Visit: https://www.cybaemtech.com/resources
- [ ] Your published blog should appear immediately
- [ ] Click "View Blog" or "View Case Study"
- [ ] Full content should load (no "No sections available")

### 4. Comments System
- [ ] Visit any blog post
- [ ] Scroll to comments section
- [ ] Submit a test comment
- [ ] Go to Admin → Comments
- [ ] Should see your comment as "pending"
- [ ] Approve the comment
- [ ] Refresh blog page - comment now visible

### 5. Browser Console
- [ ] Press F12 to open developer tools
- [ ] Check Console tab
- [ ] Should see NO errors (no 401, no 404)
- [ ] All API calls should succeed

---

## 🔍 Troubleshooting

### Issue: Still Getting 401 Errors

**Solution:**
1. Make sure you created the admin user (Step 2)
2. Clear browser cache: Ctrl+Shift+Delete
3. Try incognito/private window
4. Check phpMyAdmin: `SELECT * FROM admin_users;` should show admin user

---

### Issue: Blogs Not Showing on Resources Page

**Check:**
1. Are blogs published? (status = 'published')
2. Database connection working?
3. Visit: https://www.cybaemtech.com/backend/api/public-blogs.php
   - Should return JSON with blog data
   - If error, check `.env` file

**Fix:**
Run in phpMyAdmin:
```sql
UPDATE blog_posts SET status = 'published' WHERE status = 'draft';
```

---

### Issue: Case Studies Show "No sections available"

**Reason:** Old frontend build without API fixes

**Fix:**
1. Make sure you uploaded the NEW `dist` folder
2. Clear browser cache completely
3. Check file: `public_html/assets/index-B4QfvGG3.js` exists
4. If not, re-upload the entire dist folder

---

### Issue: Comments Get 404 Error

**Error:** `GET https://www.cybaemtech.com/api/comments.php 404`

**Reason:** Old frontend build (using wrong API path)

**Fix:**
1. Upload NEW dist folder (contains fixed paths)
2. Clear browser cache
3. Should now use: `/backend/api/comments.php` (no 404)

---

### Issue: Database Connection Failed

**Check `.env` file:**
```env
DB_HOST=82.25.105.94
DB_NAME=cybaemtech_CYB_db
DB_USER=cybaemtech_CYB_db
DB_PASSWORD=Cybaem@2025
```

**Test connection:**
1. Create a test file: `backend/test_db.php`
```php
<?php
require_once 'config/database.php';
try {
    $db = new Database();
    $conn = $db->getConnection();
    echo "✅ Database connected successfully!";
} catch(Exception $e) {
    echo "❌ Error: " . $e->getMessage();
}
?>
```
2. Visit: https://www.cybaemtech.com/backend/test_db.php
3. Should show "✅ Database connected successfully!"

---

## 📂 All Files to Upload

### Backend Files (5 files):
```
backend/config/database.php
backend/api/public-blogs.php
backend/setup.php
backend/setup_admin.sql (optional - for manual SQL)
backend/.env (rename from .env.cpanel)
```

### Frontend Files (entire dist folder):
```
dist/index.html
dist/assets/* (all files)
```

---

## 🎯 What Each Fix Does

| Issue | File | Fix |
|-------|------|-----|
| 401 Login Error | `setup.php` | Creates admin user in database |
| Blogs not showing | `database.php` | Adds .env support for database connection |
| Comments 404 | `index-B4QfvGG3.js` | Uses correct API path `/backend/api/` |
| JSON parsing errors | `public-blogs.php` | Always returns valid JSON |
| Case study empty | Frontend + Backend | Complete API path fix + DB connection |

---

## ✅ Expected Results After Deployment

### Admin Panel (https://www.cybaemtech.com/admin)
- ✅ Login works with admin/admin123
- ✅ Can create new posts
- ✅ Can publish blogs and case studies
- ✅ Can moderate comments
- ✅ Can manage media library

### Resources Page (https://www.cybaemtech.com/resources)
- ✅ Shows all published blogs and case studies
- ✅ Filter buttons work (All, Blog Posts, Case Studies)
- ✅ Search functionality works
- ✅ Cards display title, excerpt, image, tags, date

### Blog Pages (https://www.cybaemtech.com/blog/*)
- ✅ Full content loads
- ✅ Table of contents appears (for case studies)
- ✅ Comments section works
- ✅ Can post comments
- ✅ View counter increments

### No Errors
- ✅ No 401 Unauthorized errors
- ✅ No 404 Not Found errors
- ✅ No "Unexpected token '<'" JSON errors
- ✅ All API calls succeed

---

## 🔐 Security Notes

1. **Delete `backend/setup.php` after use!**
   - This file creates admin users
   - Don't leave it accessible

2. **Change default password:**
   - Default: `admin123`
   - Change to strong password after first login

3. **Backup database:**
   - Before making changes
   - Use cPanel backup tools

4. **Check file permissions:**
   - PHP files: 644
   - Directories: 755
   - .env file: 600 (not readable by others)

---

## 📞 Quick Reference

| What | URL |
|------|-----|
| Admin Login | https://www.cybaemtech.com/admin |
| Resources Page | https://www.cybaemtech.com/resources |
| Setup Script | https://www.cybaemtech.com/backend/setup.php |
| API Test | https://www.cybaemtech.com/backend/api/public-blogs.php |
| cPanel | (your cPanel URL) |
| phpMyAdmin | cPanel → Databases → phpMyAdmin |

**Default Credentials:** admin / admin123

---

## 🎉 Success!

Once deployed, you'll have a **fully functional** Cybaem Tech website with:

- ✅ Working admin panel for blog management
- ✅ Public resources page showing all blogs
- ✅ Comment system with moderation
- ✅ Media library for images
- ✅ Case studies with table of contents
- ✅ View counter and analytics
- ✅ Responsive design
- ✅ SEO optimized

**Need help? Check `ADMIN_SETUP_INSTRUCTIONS.md` for detailed admin user setup!**
