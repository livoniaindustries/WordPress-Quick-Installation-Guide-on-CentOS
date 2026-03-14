# WordPress Quick Installation Guide on CentOS

**📌 What is WordPress?** WordPress is the most popular CMS (Content Management System) in the world, powering over 40% of all websites. This guide will help you install WordPress quickly on a CentOS server.

## Prerequisites

*   A CentOS server (7 or 8) with root or sudo access
*   At least 1GB RAM (2GB recommended)
*   Port 80 (HTTP) and 443 (HTTPS) open in firewall

## Step-by-Step WordPress Installation

### Step 1: Install LAMP Stack (Apache, MariaDB, PHP)

\# Install Apache, MariaDB, PHP and required PHP extensions sudo yum install httpd mariadb-server php php-mysql php-gd php-xml php-mbstring -y # Verify installations httpd -v mysql --version php -v

**Note:** php-gd is required for image processing in WordPress (resizing, cropping, etc.)

### Step 2: Start and Enable Services

\# Start Apache sudo systemctl start httpd sudo systemctl enable httpd # Start MariaDB sudo systemctl start mariadb sudo systemctl enable mariadb # Check service status sudo systemctl status httpd sudo systemctl status mariadb

### Step 3: Secure MySQL Installation

\# Run security script to set root password and remove insecure defaults sudo mysql\_secure\_installation

Follow the prompts to:

*   Set root password
*   Remove anonymous users
*   Disallow root login remotely
*   Remove test database
*   Reload privilege tables

🔐 MySQL Secure Installation - Follow the interactive prompts

### Step 4: Create WordPress Database and User

\# Log in to MySQL as root (you'll be prompted for the password you just set) mysql -u root -p

Once logged into MySQL, run these SQL commands:

\-- Create database CREATE DATABASE wp; -- Create database user (replace 'password' with a strong password) CREATE USER wp\_user@localhost IDENTIFIED BY 'your\_strong\_password'; -- Grant user permissions to use the database GRANT ALL PRIVILEGES ON wp.\* TO wp\_user@localhost; -- Apply changes FLUSH PRIVILEGES; -- Exit MySQL EXIT;

| Parameter | Example Value | Description |
| --- | --- | --- |
| Database Name | `wp` | Name of the WordPress database |
| Database User | `wp_user` | MySQL user for WordPress |
| Database Password | `your_strong_password` | Strong password (mix of letters, numbers, symbols) |

### Step 5: Download WordPress

\# Navigate to home directory cd ~ # Download latest WordPress wget http://wordpress.org/latest.tar.gz # Extract the archive tar xzvf latest.tar.gz

**Note:** If wget is not installed, install it with: `sudo yum install wget -y`

### Step 6: Copy WordPress to Web Directory

\# Install rsync if not already installed sudo yum install rsync -y # Copy WordPress files to Apache document root sudo rsync -avP ~/wordpress/ /var/www/html/ # Create uploads directory sudo mkdir -p /var/www/html/wp-content/uploads # Set proper ownership sudo chown -R apache:apache /var/www/html/\*

**⚠️ Important:** Setting correct ownership is crucial for WordPress to be able to install plugins, themes, and upload media.

### Step 7: Configure WordPress

\# Navigate to web directory cd /var/www/html # Create wp-config.php from sample cp wp-config-sample.php wp-config.php # Edit the configuration file sudo vi wp-config.php

Find and update the following lines with your database information:

// \*\* MySQL settings - You can get this info from your web host \*\* // /\*\* The name of the database for WordPress \*/ define('DB\_NAME', 'wp'); /\*\* MySQL database username \*/ define('DB\_USER', 'wp\_user'); /\*\* MySQL database password \*/ define('DB\_PASSWORD', 'your\_strong\_password'); /\*\* MySQL hostname \*/ define('DB\_HOST', 'localhost'); /\*\* Database Charset to use in creating database tables. \*/ define('DB\_CHARSET', 'utf8'); /\*\* The Database Collate type. Don't change this if in doubt. \*/ define('DB\_COLLATE', '');

#### Add Security Keys (Optional but Recommended)

Visit [https://api.wordpress.org/secret-key/1.1/salt/](https://api.wordpress.org/secret-key/1.1/salt/) to generate security keys and add them to wp-config.php:

\# Replace the default keys with the ones from the API define('AUTH\_KEY', 'put your unique phrase here'); define('SECURE\_AUTH\_KEY', 'put your unique phrase here'); define('LOGGED\_IN\_KEY', 'put your unique phrase here'); define('NONCE\_KEY', 'put your unique phrase here'); define('AUTH\_SALT', 'put your unique phrase here'); define('SECURE\_AUTH\_SALT', 'put your unique phrase here'); define('LOGGED\_IN\_SALT', 'put your unique phrase here'); define('NONCE\_SALT', 'put your unique phrase here');

### Step 8: Configure Firewall

\# Allow HTTP and HTTPS traffic sudo firewall-cmd --permanent --add-service=http sudo firewall-cmd --permanent --add-service=https # Reload firewall to apply changes sudo firewall-cmd --reload # Verify firewall rules sudo firewall-cmd --list-all

### Step 9: Set Proper Permissions

\# Set directory permissions sudo find /var/www/html -type d -exec chmod 755 {} \\; sudo find /var/www/html -type f -exec chmod 644 {} \\; # Ensure Apache owns the files sudo chown -R apache:apache /var/www/html # Special permission for wp-content (where uploads, plugins, themes go) sudo chmod -R 775 /var/www/html/wp-content

### Step 10: Restart Apache

\# Restart Apache to apply all changes sudo systemctl restart httpd # Check Apache status sudo systemctl status httpd

## Complete WordPress Installation

**✅ WordPress is now installed!** Access the WordPress installation wizard by visiting your server's IP address or domain name in a web browser.

http://your-server-ip

🌐 WordPress Installation Wizard - Language Selection Screen

🌐 WordPress Installation Wizard - Site Information Form  
Site Title, Username, Password, Email

## WordPress Installation Wizard Steps

1.  **Select Language:** Choose your preferred language
2.  **Site Information:** Enter:
    *   Site Title
    *   Username (admin username - don't use "admin")
    *   Password (strong password)
    *   Your Email
    *   Search Engine Visibility (optional)
3.  **Install WordPress:** Click the install button
4.  **Login:** After installation, log in with your credentials

🔑 WordPress Login Page - Enter your username and password

📊 WordPress Dashboard - Welcome to WordPress!

## Post-Installation Tasks

### 1\. Install SSL Certificate (HTTPS)

\# Install Certbot for Let's Encrypt SSL sudo yum install epel-release -y sudo yum install certbot python3-certbot-apache -y # Obtain and install SSL certificate sudo certbot --apache -d yourdomain.com -d www.yourdomain.com

### 2\. Update WordPress Permalinks

Go to Settings → Permalinks and choose a structure (Post name is recommended for SEO).

### 3\. Configure .htaccess for Better Security

\# Add to /var/www/html/.htaccess # BEGIN WordPress <IfModule mod\_rewrite.c> RewriteEngine On RewriteBase / RewriteRule ^index\\.php$ - \[L\] RewriteCond %{REQUEST\_FILENAME} !-f RewriteCond %{REQUEST\_FILENAME} !-d RewriteRule . /index.php \[L\] </IfModule> # END WordPress # Protect wp-config.php <files wp-config.php> order allow,deny deny from all </files> # Disable directory browsing Options -Indexes

### 4\. Install Essential Plugins

*   **Yoast SEO** - Search engine optimization
*   **Wordfence Security** - Security and firewall
*   **W3 Total Cache** - Performance optimization
*   **UpdraftPlus** - Backups
*   **Contact Form 7** - Contact forms

## Complete Installation Script

Here's a complete bash script to automate the entire WordPress installation:

#!/bin/bash # WordPress Auto-Install Script for CentOS # Run with: bash wordpress-install.sh # Variables DB\_NAME="wp" DB\_USER="wp\_user" DB\_PASS="ChangeThisStrongPassword123!" SITE\_URL="http://$(curl -s ifconfig.me)" # Update system sudo yum update -y # Install LAMP stack sudo yum install -y httpd mariadb-server php php-mysql php-gd php-xml php-mbstring wget tar rsync # Start services sudo systemctl start httpd mariadb sudo systemctl enable httpd mariadb # Secure MySQL (auto-expect) sudo mysql -e "UPDATE mysql.user SET Password=PASSWORD('$DB\_PASS') WHERE User='root';" sudo mysql -e "DELETE FROM mysql.user WHERE User='';" sudo mysql -e "DELETE FROM mysql.user WHERE User='root' AND Host NOT IN ('localhost', '127.0.0.1', '::1');" sudo mysql -e "DROP DATABASE IF EXISTS test;" sudo mysql -e "FLUSH PRIVILEGES;" # Create WordPress database and user sudo mysql -e "CREATE DATABASE $DB\_NAME;" sudo mysql -e "CREATE USER '$DB\_USER'@'localhost' IDENTIFIED BY '$DB\_PASS';" sudo mysql -e "GRANT ALL PRIVILEGES ON $DB\_NAME.\* TO '$DB\_USER'@'localhost';" sudo mysql -e "FLUSH PRIVILEGES;" # Download and install WordPress cd ~ wget http://wordpress.org/latest.tar.gz tar xzf latest.tar.gz sudo rsync -avP ~/wordpress/ /var/www/html/ # Configure WordPress cd /var/www/html sudo cp wp-config-sample.php wp-config.php sudo sed -i "s/database\_name\_here/$DB\_NAME/" wp-config.php sudo sed -i "s/username\_here/$DB\_USER/" wp-config.php sudo sed -i "s/password\_here/$DB\_PASS/" wp-config.php # Set permissions sudo chown -R apache:apache /var/www/html sudo chmod -R 755 /var/www/html # Configure firewall sudo firewall-cmd --permanent --add-service=http sudo firewall-cmd --permanent --add-service=https sudo firewall-cmd --reload # Restart Apache sudo systemctl restart httpd echo "=========================================" echo "WordPress installation complete!" echo "Access your site at: $SITE\_URL" echo "Database Name: $DB\_NAME" echo "Database User: $DB\_USER" echo "Database Password: $DB\_PASS" echo "========================================="

## Troubleshooting

| Issue | Solution |
| --- | --- |
| 403 Forbidden error | Check file permissions: `sudo chown -R apache:apache /var/www/html` |
| Database connection error | Verify database credentials in wp-config.php, ensure MariaDB is running: `sudo systemctl status mariadb` |
| White screen of death | Enable debugging in wp-config.php: `define('WP_DEBUG', true);` |
| PHP memory limit error | Increase memory limit in wp-config.php: `define('WP_MEMORY_LIMIT', '256M');` |
| Cannot install plugins/themes | Check wp-content permissions: `sudo chmod -R 775 /var/www/html/wp-content` |
| 404 errors on pages | Update permalinks: Settings → Permalinks → Save Changes |
| Images not uploading | Check uploads directory permissions: `sudo chmod 775 /var/www/html/wp-content/uploads` |

## Security Hardening Checklist

| Security Measure | Status |
| --- | --- |
| Change default "admin" username | ✅ / ❌ |
| Use strong passwords | ✅ / ❌ |
| Install SSL certificate (HTTPS) | ✅ / ❌ |
| Keep WordPress core updated | ✅ / ❌ |
| Install security plugin (Wordfence, Sucuri) | ✅ / ❌ |
| Disable file editing in wp-config.php | ✅ / ❌ |
| Limit login attempts | ✅ / ❌ |
| Regular backups configured | ✅ / ❌ |

### Additional Security Configuration

Add these lines to wp-config.php for enhanced security:

// Disable file editing define('DISALLOW\_FILE\_EDIT', true); // Limit post revisions define('WP\_POST\_REVISIONS', 5); // Set automatic trash emptying define('EMPTY\_TRASH\_DAYS', 7); // Disable plugin/theme installation via admin (if not needed) define('DISALLOW\_FILE\_MODS', false); // Set to true to disable

## Quick Commands Reference

| Action | Command |
| --- | --- |
| Restart Apache | `sudo systemctl restart httpd` |
| Restart MariaDB | `sudo systemctl restart mariadb` |
| View Apache logs | `sudo tail -f /var/log/httpd/error_log` |
| View PHP logs | `sudo tail -f /var/log/php-fpm/error.log` |
| Check disk space | `df -h` |
| Check memory usage | `free -m` |
| Update WordPress CLI | `wp core update` (if WP-CLI installed) |

**📚 Additional Resources:**

*   [WordPress Support](https://wordpress.org/support/)
*   [WordPress Developer Resources](https://developer.wordpress.org/)
*   [WordPress Plugin Directory](https://wordpress.org/plugins/)
*   [WordPress Theme Directory](https://wordpress.org/themes/)

**🎉 Congratulations!** You have successfully installed WordPress on CentOS. Your site is now live and ready for content creation.
