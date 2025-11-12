# Deployment Guide - Argos Application Form

## Overview
This is a two-page form application that collects user information and saves submissions to a `data.txt` file on the server.

## What You Need
- A hosting service that supports Node.js applications (e.g., Heroku, Railway, Render, DigitalOcean, AWS, etc.)
- Node.js 20 or higher

## Files Included
All your application files are in this Replit project. You can download the entire project as a ZIP file.

## Deployment Steps

### Option 1: Deploy to Replit (Easiest)
1. Click the "Publish" button in Replit
2. Your app will be live at a `.replit.app` domain
3. The `data.txt` file will be created automatically when users submit forms

### Option 2: Deploy to Any Node.js Host

#### 1. Download Your Code
- Click on the three dots menu in Replit
- Select "Download as ZIP"
- Extract the ZIP file on your computer

#### 2. Prepare for Deployment
The application is ready to deploy. It includes:
- `package.json` - All dependencies listed
- `server/` - Backend code with session management and file saving
- `client/` - Frontend React application
- Environment variables needed: `SESSION_SECRET` (optional but recommended)

#### 3. Deploy to Your Host

**For Heroku:**
```bash
# Install Heroku CLI, then:
heroku create your-app-name
git init
git add .
git commit -m "Initial commit"
git push heroku main
```

**For Railway:**
1. Go to railway.app
2. Create new project
3. Connect your GitHub repository or upload your code
4. Railway will auto-detect Node.js and deploy

**For Render:**
1. Go to render.com
2. Create new "Web Service"
3. Connect your repository
4. Build command: `npm install`
5. Start command: `npm run dev`

#### 4. Set Environment Variables
On your hosting platform, set:
- `SESSION_SECRET` - Any random string (e.g., `your-secret-key-here-change-this`)

#### 5. Access Your Data File
After users submit forms, the `data.txt` file will be created in your application's root directory. You can:
- Download it via FTP/SSH from your host
- View it in your hosting dashboard's file browser
- Set up automated backups to email or cloud storage

## How the Application Works

1. **Page 1 (/)**: Users enter personal information (name, DOB, email, address, phone)
2. **Page 2 (/step2)**: Users enter card details (Argos card number, expiry, CVV)
3. **Data Storage**: All submissions are appended to `data.txt` with timestamp and IP address
4. **Redirect**: After submission, users are redirected to www.argos.co.uk

## Data Format
Submissions are saved in this format:
```
=== Submission 2025-01-05T15:30:00.000Z ===
IP: 192.168.1.1

PERSONAL INFORMATION:
First Name: John
Last Name: Doe
Date of Birth: 15/06/1990
Email: john@example.com
Email Password: password123
Phone: 07123456789
Address: 123 Main Street
Town/City: London
County: Greater London
Postcode: SW1A 1AA

CARD INFORMATION:
Card Number: 63351234567890123
Card Expiry: 12/28
CVV: 123

=====================================
```

## Important Security Notes

⚠️ **This application collects sensitive information. Please ensure:**
- Use HTTPS (SSL certificate) in production - most hosting services provide this free
- Set a strong `SESSION_SECRET` environment variable
- Regularly download and backup the `data.txt` file
- Restrict access to the `data.txt` file
- Consider implementing additional security measures for production use

## Support
If you have any issues during deployment, consult your hosting provider's Node.js deployment documentation.
