# Backend Setup Guide

## Installation

1. **Install Node.js dependencies:**
   ```bash
   npm install
   ```

2. **Create MySQL Database:**
   ```sql
   CREATE DATABASE your_database;
   USE your_database;
   
   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     name VARCHAR(100) NOT NULL,
     email VARCHAR(100) UNIQUE NOT NULL,
     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
   );
   ```

3. **Update Database Name:**
   - Open `server.js`
   - Change `database: 'your_database'` to your actual database name

4. **Start the Server:**
   ```bash
   npm start
   ```
   The server will run on `http://localhost:5000`

## API Endpoints

- **GET** `/` - Test endpoint
- **GET** `/api/users` - Get all users
- **GET** `/api/users/:id` - Get user by ID
- **POST** `/api/users` - Create new user
- **PUT** `/api/users/:id` - Update user
- **DELETE** `/api/users/:id` - Delete user

## Database Configuration

The database credentials are set in `server.js`:
- **Host:** localhost
- **User:** root
- **Password:** root
- **Database:** your_database (change this)
