# MySQL Setup Guide

## Step 1: Install MySQL

If you don't have MySQL installed:

**Option A: Install MySQL Server**
- Download from: https://dev.mysql.com/downloads/mysql/
- Install and set a root password during installation

**Option B: Use XAMPP/WAMP**
- Download XAMPP: https://www.apachefriends.org/
- Or WAMP: https://www.wampserver.com/
- Start MySQL from the control panel

## Step 2: Configure Database Connection

1. **Create `.env` file** in the project root directory

2. **Copy this template and update with your MySQL credentials:**

```env
PORT=3000
JWT_SECRET=your-secret-key-change-in-production

# MySQL Database Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password_here
DB_NAME=vehicle_service_booking
```

3. **Replace `your_mysql_password_here`** with your actual MySQL root password

**Common scenarios:**
- If MySQL has no password: `DB_PASSWORD=`
- If using XAMPP default: `DB_PASSWORD=` (usually empty)
- If you set a password: `DB_PASSWORD=yourpassword`

## Step 3: Test MySQL Connection

Make sure MySQL is running:
- Windows Services: Check if MySQL service is running
- XAMPP: Click "Start" next to MySQL in XAMPP Control Panel

## Step 4: Run Seed Script

Once MySQL is configured and running:

```bash
npm run seed
```

This will:
- Create the database if it doesn't exist
- Create all tables (users, vehicles, serviceCenters, bookings, feedback)
- Insert sample data (garage owners, service centers)

## Troubleshooting

### "Access denied" error
- Check your MySQL password in `.env` file
- Make sure MySQL service is running
- Try connecting to MySQL manually using MySQL Workbench or command line

### "Connection refused" error
- Make sure MySQL service is running
- Check if MySQL is listening on port 3306
- Verify DB_HOST is correct (usually 'localhost')

### Database already exists
- This is fine! The script will skip creating it
- Tables will be created if they don't exist

## Quick Test

Test your MySQL connection manually:

```bash
mysql -u root -p
```

Enter your password. If it works, your credentials are correct!

