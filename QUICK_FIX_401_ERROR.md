# ⚡ Quick Fix: 401 Login Error

## The Problem
```
POST https://www.cybaemtech.com/backend/api/auth.php?action=login 401 (Unauthorized)
```

## The Cause
**Admin user doesn't exist** in your cPanel database.

## The Quick Fix (2 Minutes)

### Option 1: Automatic (Easiest) ⭐

1. **Upload** `backend/setup.php` to cPanel
2. **Visit** https://www.cybaemtech.com/backend/setup.php
3. **Done!** - Admin user created automatically
4. **Delete** `backend/setup.php` for security

### Option 2: Manual SQL

1. Open **cPanel → phpMyAdmin**
2. Select database: `cybaemtech_CYB_db`
3. Click **SQL** tab
4. **Paste and run:**

```sql
INSERT INTO admin_users (username, password, email) 
VALUES (
    'admin', 
    '$2y$12$.jKbAGdJ7xcv79xIFOE.DeDhc4ea.Tmogb6XepaJx6nhfqLoBTDfu', 
    'admin@cybaemtech.com'
);
```

5. Click **Go**

---

## Login Now!

```
URL: https://www.cybaemtech.com/admin
Username: admin
Password: admin123
```

**⚠️ Change password after first login!**

---

## Then Upload Frontend

Upload entire `dist` folder to `public_html` to get all fixes.

---

**See `COMPLETE_DEPLOYMENT_GUIDE.md` for full details.**
