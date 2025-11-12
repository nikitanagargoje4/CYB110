# 🚀 START HERE - Fix Your 401 Login Error

## What's Wrong?

You're getting this error when trying to login on cPanel:
```
POST https://www.cybaemtech.com/backend/api/auth.php?action=login 401 (Unauthorized)
```

**This means:** The admin user doesn't exist in your production database yet.

**Result:**
- ❌ Can't login to admin panel
- ❌ Can't publish blogs  
- ❌ Resources page is empty (no blogs visible)

---

## ✅ The Complete Fix (Choose Your Speed)

### 🏃 Quick Fix (2 Minutes)

**Read:** `QUICK_FIX_401_ERROR.md`

**TL;DR:**
1. Upload `backend/setup.php` to cPanel
2. Visit https://www.cybaemtech.com/backend/setup.php
3. Delete setup.php
4. Login with: admin / admin123

---

### 📚 Full Deployment (10 Minutes)

**Read:** `COMPLETE_DEPLOYMENT_GUIDE.md`

**Includes:**
- Backend file upload instructions
- Frontend file upload instructions
- Admin user setup (2 methods)
- Complete testing checklist
- Troubleshooting for all issues

---

### 📋 Just Show Me What to Upload

**Read:** `FILES_TO_UPLOAD.txt`

**Quick List:**
```
Backend Files (5 files):
- backend/config/database.php
- backend/api/public-blogs.php
- backend/api/auth.php
- backend/setup.php
- backend/.env (rename from .env.cpanel)

Frontend Files:
- Entire dist/ folder → upload to public_html/
```

---

## 🎯 What Happens After Upload?

1. **Login Works:** https://www.cybaemtech.com/admin (admin/admin123)
2. **Publish Blogs:** From admin panel
3. **Blogs Appear:** On https://www.cybaemtech.com/resources
4. **Comments Work:** Post and moderate comments
5. **No Errors:** No more 401, 404, or JSON errors

---

## 📂 All Available Guides

| File | Purpose | Time |
|------|---------|------|
| **QUICK_FIX_401_ERROR.md** | Fastest fix for login error | 2 min |
| **COMPLETE_DEPLOYMENT_GUIDE.md** | Full deployment with troubleshooting | 10 min |
| **ADMIN_SETUP_INSTRUCTIONS.md** | Detailed admin user setup | 5 min |
| **FILES_TO_UPLOAD.txt** | Simple file checklist | 1 min |
| **CPANEL_COMPLETE_FIX.md** | Technical details of all fixes | Reference |

---

## 🔐 Default Login (CHANGE AFTER FIRST LOGIN!)

```
URL: https://www.cybaemtech.com/admin
Username: admin
Password: admin123
```

---

## ⚡ Fastest Path to Success

1. **Read:** QUICK_FIX_401_ERROR.md (90 seconds)
2. **Upload:** backend/setup.php to cPanel
3. **Visit:** https://www.cybaemtech.com/backend/setup.php
4. **Delete:** backend/setup.php for security
5. **Login:** https://www.cybaemtech.com/admin
6. **Upload:** dist/ folder to public_html/
7. **Done!** Everything works! 🎉

---

## ❓ Quick Questions Answered

**Q: Will this delete my existing blogs?**  
A: No! This only creates the admin user. Your blogs in the database are safe.

**Q: Why can't I see blogs on resources page?**  
A: Because you can't login to publish them yet. After fixing login, you can publish and they'll appear.

**Q: Is this safe?**  
A: Yes! We're just creating an admin user in your database. Make sure to delete setup.php after use.

**Q: What if setup.php doesn't work?**  
A: Use Method 2 (Manual SQL) from COMPLETE_DEPLOYMENT_GUIDE.md

**Q: Do I need to upload frontend files too?**  
A: Yes! The dist/ folder has fixes for comments, case studies, and API paths.

---

## 🎉 You're Almost There!

Your website is **fully functional** - it just needs the admin user created!

**Choose your guide above and follow the steps. You'll be publishing blogs in minutes! 🚀**

---

**Need Help?** All guides have detailed troubleshooting sections.
