# 🚨 SIMPLE FIX FOR YOUR CPANEL 404 ERRORS

## The Problem:
Your `api/` folder is in the WRONG location on cPanel. Apache can't find it.

---

## ✅ THE FIX - 3 Simple Steps:

### **STEP 1: Find Where Your Website Lives**

In cPanel File Manager, find the folder that contains your `index.html`:

**Most likely location:**
- `public_html/cybaemtech.com/` 

**Other possible locations:**
- `public_html/`
- `public_html/www/`

**How to check:** Open the folder and look for your website's `index.html` file. That's the RIGHT folder!

---

### **STEP 2: Download These Files from Replit**

Download these folders/files from YOUR REPLIT PROJECT:

1. **`api/`** folder (contains all these files):
   - comments.php
   - auth.php
   - blogs.php
   - public-blogs.php
   - media.php
   - contact.php
   - cors.php
   - .htaccess

2. **`config/`** folder (contains):
   - database.php

3. **`.htaccess`** file (from root of Replit project)

4. **`manifest.json`** file (from public/ folder)

5. **Everything from `dist/` folder** (after running `npm run build`):
   - index.html
   - assets/ folder

---

### **STEP 3: Upload to cPanel - SAME FOLDER as index.html**

Upload ALL these files to the **SAME FOLDER** where you found index.html in Step 1.

**Final structure should look like:**
```
public_html/cybaemtech.com/   ← (or your folder name)
    ├── api/                   ← Upload this folder here
    │   ├── .htaccess
    │   ├── comments.php
    │   ├── auth.php
    │   └── ... (all other PHP files)
    ├── config/                ← Upload this folder here
    │   └── database.php
    ├── assets/                ← Upload from dist/
    ├── index.html             ← Upload from dist/
    ├── .htaccess              ← Upload from root
    └── manifest.json          ← Upload from public/
```

---

## ✅ Test Your Fix:

After uploading, open your browser and test:

**1. Test API directly:**
```
https://cybaemtech.com/api/comments.php?blog_id=7
```
Should return: JSON data (not 404)

**2. Test your blog page:**
```
https://cybaemtech.com/blog/7
```
Comments should work with NO errors!

---

## 🔴 Common Mistakes to Avoid:

❌ **WRONG:** Uploading api/ to `public_html/api/` (different from where index.html is)
✅ **RIGHT:** Upload api/ to **SAME FOLDER** as index.html

❌ **WRONG:** Uploading backend/api/ instead of api/
✅ **RIGHT:** Upload the root-level api/ folder from Replit

❌ **WRONG:** Forgetting the .htaccess files
✅ **RIGHT:** Make sure .htaccess is uploaded to both root and api/ folders

---

## 📋 Quick Checklist:

- [ ] Found the correct folder with index.html in cPanel
- [ ] Downloaded api/ folder from Replit
- [ ] Downloaded config/ folder from Replit
- [ ] Downloaded .htaccess from Replit root
- [ ] Downloaded manifest.json from public/
- [ ] Built frontend with `npm run build`
- [ ] Downloaded all files from dist/ folder
- [ ] Uploaded ALL files to the SAME folder as index.html
- [ ] Tested https://cybaemtech.com/api/comments.php?blog_id=7
- [ ] Comments section on blog works!

---

## Still Having Issues?

Make sure:
1. File permissions are correct (api/ folder = 755, PHP files = 644)
2. You uploaded to the CORRECT domain's folder
3. .htaccess files are in the right places
4. Your database credentials match in config/database.php
