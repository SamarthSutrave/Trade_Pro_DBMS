# TradePro - Complete Project Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Authentication & Authorization Analysis](#authentication--authorization-analysis)
3. [Database Schema & ER Diagram](#database-schema--er-diagram)
4. [Technical Concepts Explained](#technical-concepts-explained)
5. [Security Implementation](#security-implementation)
6. [API Endpoints](#api-endpoints)
7. [File Structure](#file-structure)

---

## Project Overview

TradePro is a comprehensive stock trading platform built with Node.js, Express, EJS templating, and MySQL database. The platform supports user registration, stock trading, portfolio management, wallet operations, and admin functionality.

### Key Features
- User authentication and authorization
- Stock trading (buy/sell)
- Portfolio management
- Wallet operations (deposit/withdrawal)
- Transaction history
- Admin dashboard
- User management
- Stock management

---

## Authentication & Authorization Analysis

### Authentication System

The TradePro project implements a **session-based authentication system** with the following key components:

#### **1. Authentication Technologies Used:**
- **Express Session**: Uses `express-session` for session management
- **MySQL Session Store**: Uses `express-mysql-session` to store sessions in MySQL database
- **Password Hashing**: Uses `bcrypt` for secure password hashing
- **Input Validation**: Uses `express-validator` for form validation
- **Flash Messages**: Uses `connect-flash` for user feedback

#### **2. User Types and Authentication Flow:**

**Regular Users:**
```javascript
// Login process
router.post(
  "/login",
  [
    body("email").isEmail().withMessage("Please enter a valid email"),
    body("password").notEmpty().withMessage("Password is required"),
  ],
```

- Users register with username, email, and password
- Passwords are hashed using bcrypt with salt rounds of 10
- New users start with a balance of $10,000
- Session stores: `id`, `username`, `email`, `balance`, `profile_picture`

**Admin Users:**
```javascript
if (admins.length > 0) {
  // Admin login
  const admin = admins[0]
  const isMatch = await bcrypt.compare(req.body.password, admin.password)

  if (isMatch) {
    // Create admin session
    req.session.admin = {
      id: admin.id,
      username: admin.username,
      email: admin.email,
    }
```

- Admins have separate authentication flow
- Admin credentials are stored in separate `admins` table
- Admin sessions store: `id`, `username`, `email`

#### **3. Session Configuration:**
```javascript
// Session configuration
app.use(session({
  secret: process.env.SESSION_SECRET || "trading_platform_secret",
  store: sessionStore,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === "production",
    maxAge: 24 * 60 * 60 * 1000, // 24 hours
    httpOnly: true,
    sameSite: 'lax'
  },
}))
```

### Authorization System

The project implements **role-based authorization** with two distinct user roles:

#### **1. Regular User Authorization:**
```javascript
// Middleware to check if user is authenticated
const isAuthenticated = (req, res, next) => {
  if (req.session.user) {
    return next()
  }
  req.flash("error_msg", "Please log in to access this page")
  res.redirect("/auth/login")
}
```

**Protected Routes for Regular Users:**
- `/dashboard` - User dashboard
- `/stocks/:id/buy` - Buy stocks
- `/stocks/:id/sell` - Sell stocks  
- `/portfolio` - View portfolio
- `/wallet` - Manage wallet
- `/transactions` - View transaction history
- `/profile` - User profile management

#### **2. Admin Authorization:**
```javascript
// Middleware to check if user is admin
const isAdmin = (req, res, next) => {
    if (req.session.admin) {
        return next()
    }
    req.flash("error_msg", "Please log in as admin to access this page")
    res.redirect("/admin/login")
}
```

**Protected Routes for Admins:**
- `/admin/dashboard` - Admin dashboard
- `/admin/users` - Manage users
- `/admin/stocks` - Manage stocks
- `/admin/users/edit/:id` - Edit user details
- `/admin/stocks/add` - Add new stocks
- `/admin/stocks/edit/:id` - Edit stock details

### Authentication Flow Summary:

1. **Registration**: User creates account → password hashed → session created
2. **Login**: Email/password validation → bcrypt comparison → session creation
3. **Authorization**: Middleware checks session → redirects if unauthorized
4. **Logout**: Session destroyed → redirect to home page

---

## Database Schema & ER Diagram

### Complete ER Diagram

```mermaid
erDiagram
    USERS {
        int id PK
        varchar username
        varchar email UK
        varchar password
        decimal balance
        varchar profile_picture
        timestamp created_at
    }
    
    ADMINS {
        int id PK
        varchar username
        varchar email UK
        varchar password
        timestamp created_at
    }
    
    STOCKS {
        varchar id PK
        varchar name
        decimal price
        decimal change
        decimal change_percent
        bigint volume
        bigint market_cap
        varchar sector
    }
    
    HOLDINGS {
        int id PK
        int user_id FK
        varchar stock_id FK
        int quantity
        decimal avg_price
        decimal total_cost
    }
    
    TRANSACTIONS {
        int id PK
        int user_id FK
        enum type
        varchar stock_id FK
        int quantity
        decimal price
        decimal total
        decimal amount
        timestamp transaction_date
    }
    
    USERS ||--o{ HOLDINGS : "owns"
    USERS ||--o{ TRANSACTIONS : "performs"
    STOCKS ||--o{ HOLDINGS : "held_by"
    STOCKS ||--o{ TRANSACTIONS : "traded_in"
```

### Database Tables

#### **1. USERS Table**
```sql
CREATE TABLE IF NOT EXISTS users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  balance DECIMAL(15, 2) NOT NULL DEFAULT 0,
  profile_picture VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### **2. ADMINS Table**
```sql
CREATE TABLE IF NOT EXISTS admins (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### **3. STOCKS Table**
```sql
CREATE TABLE IF NOT EXISTS stocks (
  id VARCHAR(10) PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  price DECIMAL(15, 2) NOT NULL,
  `change` DECIMAL(15, 2) NOT NULL,
  change_percent DECIMAL(15, 2) NOT NULL,
  volume BIGINT NOT NULL,
  market_cap BIGINT NOT NULL,
  sector VARCHAR(50) NOT NULL
);
```

#### **4. HOLDINGS Table**
```sql
CREATE TABLE IF NOT EXISTS holdings (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  stock_id VARCHAR(10) NOT NULL,
  quantity INT NOT NULL,
  avg_price DECIMAL(15, 2) NOT NULL,
  total_cost DECIMAL(15, 2) NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (stock_id) REFERENCES stocks(id) ON DELETE CASCADE,
  UNIQUE KEY user_stock (user_id, stock_id)
);
```

#### **5. TRANSACTIONS Table**
```sql
CREATE TABLE IF NOT EXISTS transactions (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  type ENUM('BUY', 'SELL', 'DEPOSIT', 'WITHDRAWAL') NOT NULL,
  stock_id VARCHAR(10),
  quantity INT,
  price DECIMAL(15, 2),
  total DECIMAL(15, 2),
  amount DECIMAL(15, 2),
  transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (stock_id) REFERENCES stocks(id) ON DELETE SET NULL
);
```

### Relationships

1. **USERS ↔ HOLDINGS (1:Many)**: One user can have multiple stock holdings
2. **USERS ↔ TRANSACTIONS (1:Many)**: One user can have multiple transactions
3. **STOCKS ↔ HOLDINGS (1:Many)**: One stock can be held by multiple users
4. **STOCKS ↔ TRANSACTIONS (1:Many)**: One stock can be involved in multiple transactions

---

## Technical Concepts Explained

### What is Bcrypt with Salt Rounds of 10?

#### **Bcrypt Overview**
Bcrypt is a password hashing function designed specifically for securely hashing passwords. It's considered one of the most secure ways to store passwords because it's:
- **Slow by design** - Makes brute force attacks much harder
- **Adaptive** - Can be made slower as computers get faster
- **Salt-based** - Adds random data to prevent rainbow table attacks

#### **Salt Rounds Explained**
**Salt rounds = 10** means:
- The hashing process will perform **2^10 = 1,024 iterations**
- Each iteration makes the hash more secure but slower to compute
- This creates a balance between security and performance

#### **Process in TradePro**

**When a user registers:**
```javascript
// 1. Generate Salt
const salt = await bcrypt.genSalt(10)
// Result: "$2b$10$abcdefghijklmnopqrstuv"

// 2. Hash password with salt (1,024 iterations)
const hashedPassword = await bcrypt.hash(req.body.password, salt)
// Result: "$2b$10$abcdefghijklmnopqrstuvwxyz1234567890abcdefghijklmnop"
```

**When a user logs in:**
```javascript
// 1. User enters "mypassword123"
// 2. bcrypt.compare extracts salt from stored hash and hashes again
const isMatch = await bcrypt.compare("mypassword123", storedHash)
// Result: true (if password matches)
```

#### **Security Benefits**
1. **Rainbow Table Protection**: Even identical passwords hash to different values
2. **Brute Force Resistance**: 1,024 iterations make attacks much slower
3. **Adaptive**: Can increase rounds as computers get faster
4. **Industry Standard**: 10-12 rounds is considered secure for most applications

### What is a Timestamp?

#### **Timestamp Definition**
A **timestamp** is a data type that stores both **date** and **time** information in a single field. It represents a specific moment in time.

#### **Format Examples:**
```
2024-01-15 14:30:25
2024-01-15 14:30:25.123456
```

#### **Timestamp Components**
| Component | Example | Description |
|-----------|---------|-------------|
| **Date** | `2024-01-15` | Year-Month-Day |
| **Time** | `14:30:25` | Hour:Minute:Second |
| **Microseconds** | `.123456` | Optional precision |
| **Timezone** | `+00:00` | Optional timezone |

#### **Timestamp Usage in TradePro**

**1. User Registration Timestamp**
```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```
- Records when a user account was created
- Example: `2024-01-15 10:30:45`

**2. Transaction Timestamp**
```sql
transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```
- Records when each transaction occurred
- Example: `2024-01-15 14:25:30`

**3. Admin Creation Timestamp**
```sql
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
```
- Records when admin account was created

#### **MySQL TIMESTAMP Features**
- **Automatic Default Values**: Automatically sets current date/time when record is created
- **Auto-Update (Optional)**: Can automatically update when record is modified

#### **Real Examples from TradePro**

**User Registration:**
```javascript
// When user registers, timestamp is automatically set
INSERT INTO users (username, email, password, balance) 
VALUES ('john_doe', 'john@example.com', 'hashed_password', 10000)
-- created_at automatically becomes: 2024-01-15 14:30:25
```

**Stock Transaction:**
```javascript
// When user buys stocks, transaction timestamp is recorded
INSERT INTO transactions (user_id, type, stock_id, quantity, price, total)
VALUES (1, 'BUY', 'AAPL', 10, 175.43, 1754.30)
-- transaction_date automatically becomes: 2024-01-15 14:35:42
```

#### **Timestamp Benefits in Trading Platform**
1. **Transaction History**: Users can see when they bought/sold stocks
2. **User Management**: Admins can see when users joined
3. **Data Integrity**: Ensures accurate chronological records
4. **Audit Trail**: Complete record of all financial activities

---

## Security Implementation

### Security Features

#### **1. Password Security:**
- Passwords are hashed using bcrypt with salt rounds of 10
- Original passwords are never stored in plain text

#### **2. Session Security:**
- Sessions stored in MySQL database (not in memory)
- 24-hour session timeout
- HTTP-only cookies
- SameSite cookie protection
- Secure cookies in production

#### **3. Input Validation:**
```javascript
body("email").isEmail().withMessage("Please enter a valid email"),
body("password").notEmpty().withMessage("Password is required"),
```

#### **4. Global User Data Refresh:**
```javascript
// Global middleware to refresh user data on every request
app.use(async (req, res, next) => {
  if (req.session.user) {
    try {
      const [users] = await pool.query("SELECT * FROM users WHERE id = ?", [req.session.user.id])
      if (users.length > 0) {
        const user = users[0]
        req.session.user = {
          ...req.session.user,
          balance: user.balance, // Ensure balance is always up-to-date
          profile_picture: user.profile_picture
        }
      }
    } catch (error) {
      console.error("Error refreshing user data in global middleware:", error)
    }
  }
  next()
})
```

### Security Considerations

#### **Strengths:**
- ✅ **Password Hashing**: Uses bcrypt for secure password storage
- ✅ **Session Management**: Secure session configuration
- ✅ **Input Validation**: Form validation on all inputs
- ✅ **Role Separation**: Clear separation between user and admin roles
- ✅ **Database Security**: Separate tables for users and admins

#### **Areas for Improvement:**
- ⚠️ **Session Secret**: Uses default secret in development (should use environment variable)
- ⚠️ **No CSRF Protection**: Missing CSRF tokens for form submissions
- ⚠️ **No Rate Limiting**: Missing rate limiting for login attempts
- ⚠️ **No Password Complexity**: No enforcement of strong password requirements

---

## API Endpoints

### Authentication Routes
- `GET /auth/login` - Login page
- `POST /auth/login` - Login process
- `GET /auth/register` - Registration page
- `POST /auth/register` - Registration process
- `GET /auth/logout` - Logout

### User Routes
- `GET /dashboard` - User dashboard
- `GET /stocks` - View all stocks
- `GET /stocks/:id` - View specific stock
- `POST /stocks/:id/buy` - Buy stocks
- `POST /stocks/:id/sell` - Sell stocks
- `GET /portfolio` - View portfolio
- `GET /wallet` - Wallet management
- `POST /wallet/deposit` - Deposit funds
- `POST /wallet/withdraw` - Withdraw funds
- `GET /transactions` - Transaction history
- `GET /profile` - Profile management
- `POST /profile/update` - Update profile

### Admin Routes
- `GET /admin/login` - Admin login
- `GET /admin/dashboard` - Admin dashboard
- `GET /admin/users` - Manage users
- `GET /admin/users/edit/:id` - Edit user
- `POST /admin/users/edit/:id` - Update user
- `POST /admin/users/delete/:id` - Delete user
- `GET /admin/stocks` - Manage stocks
- `GET /admin/stocks/add` - Add stock form
- `POST /admin/stocks/add` - Add stock
- `GET /admin/stocks/edit/:id` - Edit stock
- `POST /admin/stocks/edit/:id` - Update stock
- `POST /admin/stocks/delete/:id` - Delete stock
- `GET /admin/logout` - Admin logout

---

## File Structure

```
TradePro/
├── app.js                 # Main application file
├── db.js                  # Database connection
├── setup.js               # Database setup script
├── package.json           # Dependencies
├── README.md              # Project readme
├── DOCUMENTATION.md       # This documentation file
├── db/                    # Database schemas
│   ├── schema.sql         # Main database schema
│   ├── admin_schema.sql   # Admin table schema
│   └── create_tables.sql  # Table creation scripts
├── routes/                # Route handlers
│   ├── auth.js            # Authentication routes
│   ├── admin.js           # Admin routes
│   ├── stocks.js          # Stock trading routes
│   ├── portfolio.js       # Portfolio management
│   ├── wallet.js          # Wallet operations
│   ├── transactions.js    # Transaction history
│   └── profile.js         # Profile management
├── views/                 # EJS templates
│   ├── layouts/           # Layout templates
│   ├── partials/          # Reusable components
│   ├── auth/              # Authentication views
│   ├── admin/             # Admin views
│   ├── stocks/            # Stock views
│   ├── portfolio/         # Portfolio views
│   ├── wallet/            # Wallet views
│   ├── transactions/      # Transaction views
│   └── profile/           # Profile views
├── public/                # Static assets
│   ├── css/               # Stylesheets
│   ├── js/                # JavaScript files
│   ├── img/               # Images
│   └── uploads/           # User uploads
└── screenshots/           # Application screenshots
```

---

## Dependencies

### Core Dependencies
- `express`: Web framework
- `ejs`: Template engine
- `mysql2`: MySQL database driver
- `bcrypt`: Password hashing
- `express-session`: Session management
- `express-mysql-session`: MySQL session store
- `express-validator`: Input validation
- `connect-flash`: Flash messages
- `multer`: File upload handling
- `method-override`: HTTP method override

### Development Dependencies
- `nodemon`: Development server with auto-restart

---

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MySQL (v8.0 or higher)
- npm or yarn

### Installation Steps
1. Clone the repository
2. Install dependencies: `npm install`
3. Set up MySQL database
4. Run database setup: `npm run setup`
5. Start the application: `npm start`

### Environment Variables
Create a `.env` file with the following variables:
```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=trading_new
SESSION_SECRET=your_session_secret
NODE_ENV=development
```

---

## Conclusion

TradePro is a well-structured trading platform with comprehensive authentication, authorization, and security features. The project demonstrates good practices in:

- **Session-based authentication** with secure password hashing
- **Role-based authorization** with separate user and admin systems
- **Proper database design** with normalized tables and relationships
- **Security considerations** including input validation and session management
- **Modular architecture** with clear separation of concerns

The main areas for improvement include adding CSRF protection, implementing rate limiting, and using environment variables for sensitive configuration.

---

*This documentation covers all aspects of the TradePro project including authentication, authorization, database design, security implementation, and technical concepts. For additional questions or clarifications, please refer to the source code or contact the development team.* 