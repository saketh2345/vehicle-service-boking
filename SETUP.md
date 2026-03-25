# Setup Guide

## Quick Start

### 1. Install MongoDB

**Option A: Local MongoDB Installation**

1. Download MongoDB Community Server from [mongodb.com](https://www.mongodb.com/try/download/community)
2. Install and start MongoDB service
3. MongoDB will run on `mongodb://localhost:27017` by default

**Option B: MongoDB Atlas (Cloud - Recommended)**

1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free account and cluster
3. Get your connection string
4. Update `.env` file with your MongoDB Atlas connection string:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/vehicle-service-booking
   ```

### 2. Install Node.js Dependencies

```bash
npm install
```

### 3. Seed Database (Optional but Recommended)

This creates sample garage owners and service centers:

```bash
npm run seed
```

### 4. Start the Server

```bash
npm start
```

The application will be available at: `http://localhost:3000`

## Troubleshooting

### MongoDB Connection Error

If you see "MongoDB connection error":
- Make sure MongoDB is running (if using local installation)
- Check your connection string in `.env` file
- Verify firewall settings if using MongoDB Atlas

### Port Already in Use

If port 3000 is already in use:
- Change the PORT in `.env` file
- Or stop the application using port 3000

## Test Accounts

After running `npm run seed`, you can use:

**Garage Owner:**
- Email: `rajesh@garage.com`
- Password: `garage123`

**Admin:**
- Email: `admin@servicebook.com`
- Password: `admin123`

You can create customer accounts through the registration page.

## Development Mode

For auto-reload during development:

```bash
npm run dev
```

This uses `nodemon` to automatically restart the server when files change.

