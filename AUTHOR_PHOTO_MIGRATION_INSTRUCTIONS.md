# Author Photo Feature - Database Migration Instructions

## Overview
The author photo feature has been successfully implemented in the code. To complete the setup, you need to apply the database migration to your cPanel MySQL database.

## What's New
- ✅ Admin panel now has an author photo upload field in the "Create New Post" form
- ✅ Backend API handles author photo uploads and storage
- ✅ Blog pages display author photos or a default admin icon
- ✅ Automatic retry mechanism for transient image loading failures

## Database Migration Required

### Step 1: Access cPanel Database
1. Log in to your cPanel account
2. Navigate to **phpMyAdmin**
3. Select your database: **cybaemtech_CYB_db**

### Step 2: Run the Migration SQL
Copy and paste the following SQL query into phpMyAdmin and execute it:

```sql
-- Add author_photo column to blog_posts table
ALTER TABLE blog_posts 
ADD COLUMN author_photo VARCHAR(500) AFTER author_title;

-- Add index for better performance
CREATE INDEX idx_blog_author_photo ON blog_posts(author_photo);
```

### Step 3: Verify the Migration
After running the SQL, verify that the new column was added:
```sql
DESCRIBE blog_posts;
```

You should see a new column called `author_photo` with type `VARCHAR(500)`.

## How to Use

### In Admin Panel
1. Go to Admin Panel → Create New Post (or Edit existing post)
2. Scroll to the "Author Photo" field
3. You can either:
   - Enter an image URL directly
   - Click the upload button (📤) to browse and upload an image
4. A preview will appear showing the uploaded photo
5. Save your post

### On Blog Page
- If an author photo is uploaded, it will display as a circular profile image
- If no author photo is uploaded, a default admin icon will display
- The photo automatically retries loading if there are temporary network issues

## Migration File Location
The migration SQL file is also saved in:
`backend/migrations/add_author_photo.sql`

## Troubleshooting
If you encounter any issues:
1. Make sure you're connected to the correct database (cybaemtech_CYB_db)
2. Verify you have ALTER TABLE permissions
3. Check that the column doesn't already exist

## Support
If you need help with the migration, please contact your database administrator or reach out for support.
