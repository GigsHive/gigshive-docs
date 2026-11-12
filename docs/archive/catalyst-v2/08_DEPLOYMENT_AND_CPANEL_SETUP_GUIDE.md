# 08. Deployment & cPanel Setup Guide - Catalyst Platform

## 1. Prerequisites & cPanel Requirements

Before deploying Catalyst to your cPanel hosting server, confirm your hosting account meets the following minimum requirements:

* **PHP Version**: PHP 8.3+ (with `BCMath`, `Ctype`, `Fileinfo`, `JSON`, `Mbstring`, `OpenSSL`, `PDO`, `Tokenizer`, `XML`, `Zip` extensions enabled).
* **Database**: MySQL 8.0+ or MariaDB 10.6+.
* **Web Server**: Apache 2.4+ or LiteSpeed Web Server with `mod_rewrite` enabled.
* **SSL Certificate**: Active Let's Encrypt / AutoSSL certificate.
* **SSH Access**: Recommended (cPanel Terminal or SSH key connection).

---

## 2. Step-by-Step cPanel Deployment Guide

### Step 1: Clone Repository via cPanel Git Version Control or SSH

#### Option A: Via SSH (Recommended)
1. Connect to your cPanel server via SSH:
   ```bash
   ssh -p 22 username@yourdomain.ng
   ```
2. Navigate to your user home directory (outside `public_html`):
   ```bash
   cd /home/username/
   git clone https://github.com/your-org/catalyst.git catalyst_app
   ```

#### Option B: Via cPanel UI
1. Log into cPanel, go to **Files** -> **Git Version Control**.
2. Click **Create**, enter Repository URL, and set repository path to `/home/username/catalyst_app`.

---

### Step 2: Install Composer Dependencies & Build Frontend Assets

1. Navigate to the project directory:
   ```bash
   cd /home/username/catalyst_app
   ```
2. Install PHP production dependencies:
   ```bash
   composer install --no-dev --optimize-autoloader
   ```
3. Build frontend production bundle (Vue/React + Tailwind CSS):
   ```bash
   npm install
   npm run build
   ```

---

### Step 3: Configure Environment Variables (`.env`)

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` using nano or cPanel File Manager and configure production values:

```ini
APP_NAME=Catalyst
APP_ENV=production
APP_KEY= # Generate via php artisan key:generate
APP_DEBUG=false
APP_URL=https://catalyst.ng

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=username_catalyst_db
DB_USERNAME=username_catalyst_user
DB_PASSWORD=YourStrongDatabasePassword123!

PAYSTACK_PUBLIC_KEY=pk_live_xxxxxxxxxxxxxxxxxxxxxxxx
PAYSTACK_SECRET_KEY=sk_live_xxxxxxxxxxxxxxxxxxxxxxxx
PAYSTACK_PAYMENT_URL=https://api.paystack.co

REVIEW_WINDOW_DEFAULT_HOURS=120

MAIL_MAILER=smtp
MAIL_HOST=mail.catalyst.ng
MAIL_PORT=465
MAIL_USERNAME=notifications@catalyst.ng
MAIL_PASSWORD=YourMailPassword123!
MAIL_ENCRYPTION=ssl
MAIL_FROM_ADDRESS="notifications@catalyst.ng"
MAIL_FROM_NAME="Catalyst Platform"
```

3. Generate application security key:
   ```bash
   php artisan key:generate
   ```

---

### Step 4: Create MySQL Database & Run Migrations

1. In cPanel, navigate to **Databases** -> **MySQL Database Wizard**.
2. Create database name: `username_catalyst_db`.
3. Create user: `username_catalyst_user` with a secure password.
4. Grant **ALL PRIVILEGES** to the user on the created database.
5. Run migrations and initial seeders in terminal:
   ```bash
   php artisan migrate --force
   php artisan db:seed --force
   ```

---

### Step 5: Web Root Configuration (`public_html` Symlink or Linking)

On cPanel, visitors access `public_html`. Connect `public_html` to your Laravel app's `public/` directory:

#### Method A: Symlink (If hosting on Primary Domain)
1. Backup and clear existing `public_html` directory:
   ```bash
   cd /home/username/
   rm -rf public_html
   ln -s /home/username/catalyst_app/public public_html
   ```

#### Method B: Subdomain / Addon Domain Document Root
1. Go to cPanel -> **Domains**.
2. Set Document Root for `catalyst.ng` directly to `/home/username/catalyst_app/public`.

---

### Step 6: Configure Storage Symlink & Permissions

1. Create storage symlink for public avatars/assets:
   ```bash
   cd /home/username/catalyst_app
   php artisan storage:link
   ```
2. Set correct directory write permissions for storage & cache:
   ```bash
   chmod -R 775 storage bootstrap/cache
   ```

---

### Step 7: Configure cPanel Cron Job for Review Timers & Queues

1. Open cPanel -> **Advanced** -> **Cron Jobs**.
2. Set Schedule: **Once Per Minute** (`* * * * *`).
3. Enter Command:
   ```bash
   /usr/local/bin/php /home/username/catalyst_app/artisan schedule:run >> /dev/null 2>&1
   ```
   *(Note: Replace `/usr/local/bin/php` with your cPanel PHP path, e.g. `/usr/bin/php` or `/opt/cpanel/ea-php83/root/usr/bin/php` if using multi-PHP).*

---

### Step 8: Production Deployment Script (`deploy.sh`)

Save this script in `/home/username/catalyst_app/deploy.sh` for fast 1-click updates:

```bash
#!/bin/bash
set -e

echo "🚀 Starting Catalyst Production Deployment..."

# 1. Pull latest code
git pull origin main

# 2. Install/Update PHP dependencies
composer install --no-dev --optimize-autoloader

# 3. Compile frontend assets
npm install
npm run build

# 4. Run database migrations
php artisan migrate --force

# 5. Clear and recreate optimized application cache
php artisan config:cache
php artisan route:cache
php artisan view:cache

echo "✅ Catalyst Deployed Successfully!"
```

Make deploy script executable:
```bash
chmod +x deploy.sh
```
Run whenever updating code: `./deploy.sh`.
