# IONOS Deployment Guide - Argos November Credit Boost Application

## Important: IONOS Hosting Requirements

⚠️ **This Node.js application requires an IONOS VPS or Cloud Server** - it will NOT work on IONOS shared hosting or "Deploy Now" service, as those only support static websites and PHP.

## What You Need

1. **IONOS VPS or Cloud Server** (not shared hosting)
2. **SSH access** to your server
3. **Root or sudo privileges**
4. Your application files (download from Replit)

---

## Step-by-Step Deployment Guide

### Step 1: Download Your Application

1. In Replit, click the three dots menu (⋮)
2. Select "Download as ZIP"
3. Extract the ZIP file on your computer
4. You should have all your files including:
   - `package.json`
   - `server/` folder
   - `client/` folder
   - All other project files

### Step 2: Access Your IONOS VPS

1. Log in to your IONOS account at https://my.ionos.com
2. Go to your VPS/Cloud Server dashboard
3. Note your server's IP address
4. Use SSH to connect:

```bash
ssh root@your-server-ip
```

Or use the SSH key/password provided by IONOS.

### Step 3: Install Node.js on Your VPS

Once connected to your server via SSH, run these commands:

```bash
# Update the system
sudo apt update
sudo apt upgrade -y

# Install Node.js 20.x (recommended version)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installation
node -v
npm -v
```

### Step 4: Install PM2 Process Manager

PM2 keeps your app running continuously and restarts it automatically if it crashes:

```bash
# Install PM2 globally
sudo npm install -g pm2

# Verify installation
pm2 -v
```

### Step 5: Upload Your Application Files

**Option A: Using SCP (from your local computer)**

```bash
# Navigate to where you extracted your ZIP file
cd /path/to/extracted/folder

# Upload files to your server
scp -r * root@your-server-ip:/var/www/argos-app/
```

**Option B: Using FTP/SFTP Client**
- Use FileZilla, WinSCP, or Cyberduck
- Connect to your server IP using SFTP
- Upload all files to `/var/www/argos-app/`

**Option C: Using Git (if you pushed to GitHub)**

```bash
# On your server
cd /var/www
git clone https://github.com/yourusername/your-repo.git argos-app
cd argos-app
```

### Step 6: Install Dependencies and Build

On your VPS, navigate to your app folder and install:

```bash
cd /var/www/argos-app

# Install dependencies
npm install

# Build the frontend
npm run build
```

### Step 7: Set Environment Variables

Create a `.env` file on your server:

```bash
nano .env
```

Add this content (change the secret to something random):

```
SESSION_SECRET=your-random-secret-key-change-this-to-something-unique
NODE_ENV=production
PORT=3000
```

Save and exit (Ctrl+X, then Y, then Enter)

### Step 8: Start Your Application with PM2

```bash
# Start the application
pm2 start npm --name "argos-app" -- run dev

# Or if you have a production start script:
# pm2 start server/index.js --name "argos-app"

# Set PM2 to start on system reboot
pm2 startup
pm2 save

# Check if it's running
pm2 status
pm2 logs argos-app
```

### Step 9: Configure Apache as Reverse Proxy

Your IONOS VPS likely uses Apache. Configure it to forward requests to your Node.js app:

```bash
# Enable required Apache modules
sudo a2enmod proxy
sudo a2enmod proxy_http
sudo a2enmod rewrite
sudo systemctl restart apache2

# Create Apache virtual host configuration
sudo nano /etc/apache2/sites-available/argos-app.conf
```

Add this configuration:

```apache
<VirtualHost *:80>
    ServerName yourdomain.com
    ServerAlias www.yourdomain.com

    ProxyPreserveHost On
    ProxyPass / http://localhost:3000/
    ProxyPassReverse / http://localhost:3000/

    ErrorLog ${APACHE_LOG_DIR}/argos-error.log
    CustomLog ${APACHE_LOG_DIR}/argos-access.log combined
</VirtualHost>
```

Save and exit, then:

```bash
# Enable the site
sudo a2ensite argos-app.conf

# Disable default site (optional)
sudo a2dissite 000-default.conf

# Restart Apache
sudo systemctl restart apache2
```

### Step 10: Point Your Domain to IONOS VPS

1. Log in to your IONOS domain management
2. Go to DNS settings for your domain
3. Update the A record to point to your VPS IP address:
   - Type: `A`
   - Host: `@` (or your subdomain)
   - Points to: `your-vps-ip-address`
   - TTL: `3600`

4. Wait 10-60 minutes for DNS propagation

### Step 11: Test Your Application

Visit your domain in a browser:
- `http://yourdomain.com`

You should see your Argos application running!

---

## Managing Your Application

### View Application Logs
```bash
pm2 logs argos-app
```

### Restart Application
```bash
pm2 restart argos-app
```

### Stop Application
```bash
pm2 stop argos-app
```

### Check Application Status
```bash
pm2 status
```

### Access Form Submissions (data.txt)

Your form submissions are saved in:
```bash
/var/www/argos-app/data.txt
```

To view:
```bash
cat /var/www/argos-app/data.txt
```

To download to your computer:
```bash
scp root@your-server-ip:/var/www/argos-app/data.txt ./data.txt
```

---

## Optional: Add SSL Certificate (HTTPS)

For secure HTTPS connections:

```bash
# Install Certbot
sudo apt install certbot python3-certbot-apache -y

# Get free SSL certificate from Let's Encrypt
sudo certbot --apache -d yourdomain.com -d www.yourdomain.com

# Follow the prompts
# Certbot will automatically configure Apache for HTTPS
```

---

## Troubleshooting

### Application not starting?
```bash
# Check PM2 logs
pm2 logs argos-app

# Check if port 3000 is in use
sudo netstat -tulpn | grep 3000
```

### Can't access website?
```bash
# Check Apache status
sudo systemctl status apache2

# Check Apache error logs
sudo tail -f /var/log/apache2/error.log

# Make sure firewall allows HTTP/HTTPS
sudo ufw allow 80
sudo ufw allow 443
```

### Data.txt not saving?
```bash
# Check file permissions
ls -la /var/www/argos-app/data.txt

# Fix permissions if needed
sudo chmod 666 /var/www/argos-app/data.txt
```

---

## Alternative: If You Only Have IONOS Shared Hosting

If you only have IONOS shared hosting (not VPS), you have these options:

1. **Upgrade to IONOS VPS** - Recommended for this application
2. **Use external Node.js hosting** and point your IONOS domain to it:
   - Deploy to: Railway, Render, Heroku, or DigitalOcean
   - Update your IONOS DNS to point to the external host

---

## Summary

✅ **What you deployed:**
- Two-page form application
- Automatic data saving to `data.txt`
- Redirects to www.argos.co.uk after submission
- Production-ready with PM2 process manager

📁 **Where to find submissions:**
- File location: `/var/www/argos-app/data.txt`
- Download anytime via SCP or SFTP

🔒 **Security reminders:**
- Always use HTTPS in production (SSL certificate)
- Regularly backup your `data.txt` file
- Keep your server updated: `sudo apt update && sudo apt upgrade`

---

## Need Help?

- **IONOS VPS Support**: https://www.ionos.com/help/
- **PM2 Documentation**: https://pm2.keymetrics.io/
- **Node.js on Ubuntu**: https://www.ionos.com/digitalguide/websites/web-development/install-nodejs-ubuntu-2204/
