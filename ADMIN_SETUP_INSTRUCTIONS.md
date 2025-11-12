# 🔐 Admin User Setup for cPanel

## Problem
You're getting **401 Unauthorized** errors when trying to login to the admin panel on cPanel because the admin user doesn't exist in the production database.

## Solution (Choose ONE method)

---

## ✅ Method 1: Automatic Setup (RECOMMENDED - Easiest)

### Step 1: Upload setup.php
1. Upload `backend/setup.php` to your cPanel `backend` folder
2. Make sure `backend/.env` file exists with correct database credentials

### Step 2: Run the Setup
1. Visit in your browser: **https://www.cybaemtech.com/backend/setup.php**
2. The page will:
   - Check database connection ✅
   - Create admin user automatically ✅
   - Show you the login credentials ✅

### Step 3: Delete setup.php (IMPORTANT!)
**For security, delete `backend/setup.php` immediately after setup!**

### Step 4: Login to Admin
- URL: https://www.cybaemtech.com/admin
- Username: `admin`
- Password: `admin123`

**⚠️ CHANGE THE PASSWORD after first login!**

---

## ✅ Method 2: Manual SQL (If Method 1 doesn't work)

### Step 1: Login to cPanel phpMyAdmin
1. Go to your cPanel
2. Click "phpMyAdmin"
3. Select database: `cybaemtech_CYB_db`

### Step 2: Run SQL Query
Click the "SQL" tab and paste this query:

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

Click "Go" to execute.

### Step 3: Verify
Run this query to confirm:
```sql
SELECT id, username, email, created_at FROM admin_users WHERE username = 'admin';
```

You should see the admin user listed.

### Step 4: Login
- URL: https://www.cybaemtech.com/admin
- Username: `admin`
- Password: `admin123`

---

## 🎯 After Setup

### Test Everything:
1. ✅ Login to admin panel: https://www.cybaemtech.com/admin
2. ✅ Publish a new blog post
3. ✅ Visit resources page: https://www.cybaemtech.com/resources
4. ✅ Your published blog should appear!

### Change Default Password:
For security, create a new admin user with a strong password:

```sql
-- Create new admin with strong password
INSERT INTO admin_users (username, password, email) 
VALUES (
    'your_username', 
    '$2y$12$YOUR_HASHED_PASSWORD_HERE', 
    'your_email@cybaemtech.com'
);
```

To generate a hashed password, you can use this PHP code:
```php
<?php
echo password_hash('your_strong_password', PASSWORD_DEFAULT);
?>
```

Or use an online bcrypt generator (make sure it's bcrypt/PASSWORD_DEFAULT compatible).

---

## 🔍 Troubleshooting

### Still Getting 401 Errors?

**Check 1: Database Connection**
Visit: https://www.cybaemtech.com/backend/api/public-blogs.php
- Should return JSON with blog posts
- If you see an error, check your `.env` file

**Check 2: Admin User Exists**
In phpMyAdmin, run:
```sql
SELECT * FROM admin_users;
```
- Should show the admin user
- If empty, run Method 2 above

**Check 3: Browser Cache**
- Clear browser cache (Ctrl+Shift+Delete)
- Try in incognito/private window

**Check 4: Session Configuration**
Make sure your PHP session is working on cPanel:
1. Check PHP version (should be 7.4 or higher)
2. Check session.save_path is writable
3. Check cookies are not blocked

---

## 📝 Default Credentials

**⚠️ These are the DEFAULT credentials - change them after first login!**

```
Username: admin
Password: admin123
Email: admin@cybaemtech.com
```

---

## ✅ Success Checklist

After completing setup, you should be able to:
- [ ] Login to https://www.cybaemtech.com/admin
- [ ] See "All Content" page with your blogs
- [ ] Click "Create New Post" button
- [ ] Publish a blog post
- [ ] See published post on https://www.cybaemtech.com/resources
- [ ] No 401 errors in browser console

---

## 🎉 That's It!

Once the admin user is created, everything will work:
- ✅ Login to admin panel
- ✅ Publish blog posts
- ✅ Moderate comments
- ✅ Manage media library
- ✅ View analytics

**Your website is now fully functional! 🚀**
