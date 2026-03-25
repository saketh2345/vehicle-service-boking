# Quick Start Guide 🚀

## Step-by-Step Instructions

### 1. Install MySQL

**If you don't have MySQL:**
- Download XAMPP: https://www.apachefriends.org/
- Install and start MySQL from XAMPP Control Panel
- Default setup usually has no password

**Or install MySQL Server directly:**
- Download from: https://dev.mysql.com/downloads/mysql/

### 2. Configure Database

Create a `.env` file in the project root with:

```env
PORT=3000
JWT_SECRET=your-secret-key-change-in-production

# MySQL Configuration
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=vehicle_service_booking
```

**Note:** If your MySQL has a password, put it in `DB_PASSWORD`. If no password, leave it empty.

### 3. Install dependencies

```bash
npm install
```

### 4. Seed the database

```bash
npm run seed
```

This creates:
- Database and all tables
- 3 garage owners with service centers
- 1 admin user
- Sample services (Oil Change ₹600, Full Service ₹1500, Washing ₹300)

### 5. Start the server

```bash
npm start
```

### 6. Open your browser

Go to: **http://localhost:3000**

## Test the Application

### As a Customer:
1. Click "Register" → Select "Customer" role
2. Fill in your details and register
3. Add a vehicle (Registration Number, Model, Type)
4. Click "Book a Service"
5. Follow the booking flow

### As a Garage Owner:
1. Login with: `rajesh@garage.com` / `garage123`
2. You'll see "Rajesh Auto Service" in your dashboard
3. View bookings in the "Bookings" tab
4. Approve/Reject pending bookings

## Common Issues

**MySQL Connection Error:**
- Make sure MySQL is running (XAMPP Control Panel or Windows Services)
- Check `.env` file has correct password (or empty if no password)
- See `MYSQL_SETUP.md` for detailed troubleshooting

**Port 3000 already in use:**
- Change PORT in `.env` file
- Or use: `set PORT=3001 && npm start` (Windows)

**Module not found errors:**
- Run `npm install` again

## Features Demonstrated

✅ User Registration & Login  
✅ Vehicle Management  
✅ Service Center Listing  
✅ Multi-step Booking Flow  
✅ Booking Status Tracking  
✅ Garage Dashboard  
✅ Customer Dashboard  
✅ Feedback System  
✅ MySQL Database Backend

Enjoy your hackathon project! 🎉
