<p align="center">
  <img src="https://img.icons8.com/color/96/000000/organic-food.png" alt="Fresh Connect Logo" width="120"/>
</p>

<h1 align="center">🥬 Fresh Connect</h1>

<p align="center">
  <strong>A Complete Food Marketplace & Restaurant Management Ecosystem</strong>
</p>

<p align="center">
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#api-documentation">API</a> •
  <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/Node.js-18.x-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/MongoDB-6.x-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
  <img src="https://img.shields.io/badge/Express-4.x-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/TailwindCSS-3.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="TailwindCSS"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/>
  <img src="https://img.shields.io/badge/Maintained-Yes-green.svg?style=flat-square" alt="Maintained"/>
  <img src="https://img.shields.io/badge/BCA-Semester%206-blue.svg?style=flat-square" alt="BCA Sem 6"/>
</p>

---

## 📋 Table of Contents

- [About The Project](#-about-the-project)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [API Documentation](#-api-documentation)
- [Screenshots](#-screenshots)
- [Database Schema](#-database-schema)
- [Contributing](#-contributing)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)

---

## 🌟 About The Project

**Fresh Connect** is a comprehensive full-stack web application designed to bridge the gap between food sellers, restaurants, and consumers. This platform promotes sustainable food consumption by featuring **urgent sales** for near-expiry products and **free food listings** to reduce food waste.

### 🎯 Problem Statement

- Food waste is a major global issue with millions of tons wasted annually
- Small restaurants and sellers lack digital presence for reaching customers
- Consumers miss out on good deals due to lack of a unified platform
- No proper system exists for managing leftover food distribution

### 💡 Our Solution

Fresh Connect provides a unified ecosystem where:
- **Restaurants** can manage their operations, menus, and reduce food waste
- **Sellers** can list products with special urgent sales features
- **Consumers** can discover deals, track orders, and access free food listings
- **Admins** can oversee the entire platform efficiently

---

## 🚀 Key Features

### 👤 Customer Portal
| Feature | Description |
|---------|-------------|
| 🔐 **Authentication** | Secure JWT-based login/registration |
| 🛒 **Shopping Cart** | Add, remove, and manage products |
| 💝 **Wishlist** | Save favorite items for later |
| 📍 **Order Tracking** | Real-time order status updates |
| 💳 **Payment Gateway** | Secure payment processing |
| 🔍 **Product Search** | Advanced search with filters |
| ⭐ **Reviews & Ratings** | Rate and review products/restaurants |
| 🆓 **Free Food Listings** | Access surplus food distributions |
| ⚡ **Urgent Sales** | Grab discounted near-expiry products |
| ✅ **Verified Restaurants** | Browse trusted verified establishments |

### 🏪 Seller Dashboard
| Feature | Description |
|---------|-------------|
| 📊 **Analytics Dashboard** | Sales insights and statistics |
| 📦 **Product Management** | Add, edit, categorize products |
| 🛍️ **Order Management** | Process and track orders |
| 💰 **Payment Management** | View earnings and payment history |
| 📝 **Review Management** | Respond to customer reviews |
| ⚡ **Urgent Sales** | Create time-sensitive deals |
| ✅ **Verification System** | Get verified seller badge |
| 📞 **Support System** | Access customer support |

### 🏨 Hotel Owner Portal
| Feature | Description |
|---------|-------------|
| 📈 **Analytics Dashboard** | Comprehensive business analytics |
| 🍽️ **Menu Management** | Digital menu creation and updates |
| 📦 **Inventory Management** | Track stock levels |
| 👥 **Staff Management** | Manage team members |
| 🛒 **Order Management** | Handle incoming orders |
| 🍕 **Leftover Food** | List surplus food for distribution |
| ⚡ **Urgent Sales** | Quick sale for excess inventory |
| 💬 **Customer Feedback** | View and respond to feedback |
| 📜 **Purchase History** | Track all purchases |
| ✅ **Verification Badge** | Display verified status |

### 🛡️ Admin Panel
| Feature | Description |
|---------|-------------|
| 👥 **User Management** | Manage all platform users |
| ✅ **Hotel Verification** | Verify restaurant authenticity |
| ✅ **Seller Verification** | Verify seller accounts |
| 📋 **Order Monitoring** | Oversee all platform orders |
| 💳 **Payment Management** | Handle payment disputes |
| 📊 **Analytics** | Platform-wide statistics |
| 📝 **Content Management** | Manage platform content |
| 🚨 **Complaint Handling** | Resolve user complaints |
| 📄 **Report Generation** | Generate business reports |
| ⚙️ **System Settings** | Configure platform settings |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        FRESH CONNECT                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │   Customer   │  │    Seller    │  │ Hotel Owner  │           │
│  │   Portal     │  │   Dashboard  │  │   Portal     │           │
│  │  (React.js)  │  │  (React.js)  │  │  (React.js)  │           │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘           │
│         │                 │                 │                    │
│         └────────────────┬┴─────────────────┘                    │
│                          │                                       │
│                   ┌──────▼───────┐                               │
│                   │   Admin      │                               │
│                   │   Panel      │                               │
│                   │  (React.js)  │                               │
│                   └──────┬───────┘                               │
│                          │                                       │
│  ┌───────────────────────▼────────────────────────────────────┐ │
│  │                    REST API Layer                          │ │
│  │                   (Express.js + Node.js)                   │ │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────────────┐  │ │
│  │  │  Auth   │ │ Orders  │ │Products │ │   Analytics     │  │ │
│  │  │ Routes  │ │ Routes  │ │ Routes  │ │    Routes       │  │ │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────────────┘  │ │
│  └────────────────────────┬───────────────────────────────────┘ │
│                           │                                      │
│                    ┌──────▼───────┐                              │
│                    │   MongoDB    │                              │
│                    │   Database   │                              │
│                    └──────────────┘                              │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 💻 Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) | UI Library |
| ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white) | Build Tool |
| ![TailwindCSS](https://img.shields.io/badge/TailwindCSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white) | Styling |
| ![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat&logo=react-router&logoColor=white) | Navigation |
| ![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat&logo=axios&logoColor=white) | HTTP Client |
| ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white) | Data Visualization |

### Backend
| Technology | Purpose |
|------------|---------|
| ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) | Runtime Environment |
| ![Express](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white) | Web Framework |
| ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white) | Database |
| ![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat&logoColor=white) | ODM |
| ![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white) | Authentication |
| ![Bcrypt](https://img.shields.io/badge/Bcrypt-003A70?style=flat&logoColor=white) | Password Hashing |

### DevOps & Tools
| Technology | Purpose |
|------------|---------|
| ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) | Version Control |
| ![npm](https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white) | Package Manager |
| ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white) | API Testing |
| ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visual-studio-code&logoColor=white) | IDE |

---

## 📁 Project Structure

```
Fresh-Connect/
│
├── 📂 admin/                      # Admin Panel (React)
│   ├── 📂 src/
│   │   ├── 📂 components/         # Reusable UI components
│   │   ├── 📂 pages/              # Admin pages
│   │   │   ├── Analytics.jsx
│   │   │   ├── ComplaintHandling.jsx
│   │   │   ├── ContentManagement.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── HotelVerification.jsx
│   │   │   ├── OrderMonitoring.jsx
│   │   │   ├── PaymentManagement.jsx
│   │   │   ├── ReportGeneration.jsx
│   │   │   ├── SellerVerification.jsx
│   │   │   ├── SystemSettings.jsx
│   │   │   └── UserManagement.jsx
│   │   ├── 📂 contexts/           # React Context providers
│   │   ├── 📂 services/           # API services
│   │   └── 📂 api/                # API routes
│   └── 📄 package.json
│
├── 📂 Major-Project-main/         # Main Application
│   │
│   ├── 📂 frontend/               # Customer & Seller Frontend (React + Vite)
│   │   ├── 📂 src/
│   │   │   ├── 📂 pages/
│   │   │   │   ├── 📂 user/       # Customer pages
│   │   │   │   │   ├── HomePage.jsx
│   │   │   │   │   ├── ShoppingCart.jsx
│   │   │   │   │   ├── OrderTracking.jsx
│   │   │   │   │   ├── PaymentGateway.jsx
│   │   │   │   │   ├── ProductSearch.jsx
│   │   │   │   │   ├── UrgentSales.jsx
│   │   │   │   │   ├── FreeFoodListings.jsx
│   │   │   │   │   └── ...
│   │   │   │   ├── 📂 seller/     # Seller pages
│   │   │   │   │   ├── Dashboard.jsx
│   │   │   │   │   ├── Products.jsx
│   │   │   │   │   ├── Orders.jsx
│   │   │   │   │   ├── Analytics.jsx
│   │   │   │   │   └── ...
│   │   │   │   └── 📂 hotelOwner/ # Hotel owner pages
│   │   │   │       ├── Dashboard.jsx
│   │   │   │       ├── MenuManagement.jsx
│   │   │   │       ├── Inventory.jsx
│   │   │   │       ├── LeftoverFood.jsx
│   │   │   │       └── ...
│   │   │   ├── 📂 components/     # Shared components
│   │   │   ├── 📂 context/        # State management
│   │   │   └── 📂 utils/          # Utility functions
│   │   └── 📄 package.json
│   │
│   └── 📂 backend/                # Backend API (Node.js + Express)
│       ├── 📂 controllers/        # Request handlers
│       ├── 📂 models/             # MongoDB schemas
│       ├── 📂 routes/             # API routes
│       ├── 📂 middleware/         # Custom middleware
│       ├── 📂 config/             # Configuration files
│       ├── 📂 utils/              # Utility functions
│       └── 📄 package.json
│
├── 📂 database-data/              # Sample database data
├── 📄 README.md                   # This file
├── 📄 LICENSE                     # MIT License
├── 📄 CONTRIBUTING.md             # Contribution guidelines
└── 📄 .gitignore                  # Git ignore rules
```

---

## ⚡ Installation

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16.x or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v6.x or higher) - [Download](https://www.mongodb.com/try/download/community)
- **Git** - [Download](https://git-scm.com/)
- **npm** or **yarn**

### 🔧 Step-by-Step Setup

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/VivekGhantiwala/Fresh-Connect.git
cd Fresh-Connect
```

#### 2️⃣ Backend Setup

```bash
# Navigate to backend directory
cd Major-Project-main/backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Edit .env with your configurations
# MONGODB_URI=mongodb://localhost:27017/freshconnect
# JWT_SECRET=your_super_secret_key
# PORT=5001

# Start the backend server
npm run dev
```

#### 3️⃣ Frontend Setup

```bash
# Open a new terminal
# Navigate to frontend directory
cd Major-Project-main/frontend

# Install dependencies
npm install

# Create environment file
echo "VITE_BASE_URL=http://localhost:5001/api" > .env

# Start the frontend development server
npm run dev
```

#### 4️⃣ Admin Panel Setup

```bash
# Open a new terminal
# Navigate to admin directory
cd admin

# Install dependencies
npm install

# Start the admin panel
npm start
```

#### 5️⃣ Seed Database (Optional)

```bash
cd Major-Project-main/backend
npm run seed
```

### 🌐 Access the Application

| Portal | URL |
|--------|-----|
| 👤 Customer Frontend | http://localhost:5173 |
| 🛡️ Admin Panel | http://localhost:3000 |
| 🔌 Backend API | http://localhost:5001 |

---

## 📖 Usage

### Customer Flow
1. **Register/Login** to the platform
2. **Browse Products** or search for specific items
3. **Add to Cart** and manage your shopping cart
4. **Checkout** with secure payment
5. **Track Orders** in real-time
6. **Rate & Review** products/restaurants

### Seller Flow
1. **Register** as a seller
2. **Complete Verification** for trust badge
3. **Add Products** to your store
4. **Manage Orders** and shipments
5. **View Analytics** and grow your business

### Hotel Owner Flow
1. **Register** your restaurant
2. **Get Verified** for authenticity badge
3. **Manage Menu** items digitally
4. **Track Inventory** and orders
5. **List Leftover Food** to reduce waste

---

## 📚 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | User login |
| GET | `/api/auth/profile` | Get user profile |
| PUT | `/api/auth/profile` | Update profile |

### Product Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get single product |
| POST | `/api/products` | Create product |
| PUT | `/api/products/:id` | Update product |
| DELETE | `/api/products/:id` | Delete product |

### Order Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/orders` | Get user orders |
| POST | `/api/orders` | Create new order |
| GET | `/api/orders/:id` | Get order details |
| PUT | `/api/orders/:id/status` | Update order status |

<details>
<summary><b>View All API Endpoints</b></summary>

### Cart Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/cart` | Get user cart |
| POST | `/api/cart/add` | Add item to cart |
| DELETE | `/api/cart/:itemId` | Remove from cart |

### Hotel Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/hotels` | Get all hotels |
| GET | `/api/hotels/:id` | Get hotel details |
| POST | `/api/hotels` | Register hotel |
| GET | `/api/hotels/:id/menu` | Get hotel menu |

### Analytics Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/analytics/dashboard` | Dashboard stats |
| GET | `/api/analytics/sales` | Sales analytics |
| GET | `/api/analytics/orders` | Order analytics |

</details>

---

## 📸 Screenshots

<details>
<summary><b>Click to View Screenshots</b></summary>

### 🏠 Home Page
> *Customer landing page with featured products and restaurants*

### 🛒 Shopping Cart
> *Cart management with quantity controls*

### 📊 Seller Dashboard
> *Analytics and order management for sellers*

### 🍽️ Hotel Owner Dashboard
> *Comprehensive restaurant management interface*

### 🛡️ Admin Panel
> *Platform administration and monitoring*

</details>

---

## 🗄️ Database Schema

### User Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  password: String (hashed),
  role: ['customer', 'seller', 'hotel_owner', 'admin'],
  isVerified: Boolean,
  createdAt: Date,
  updatedAt: Date
}
```

### Product Collection
```javascript
{
  _id: ObjectId,
  name: String,
  description: String,
  price: Number,
  category: String,
  seller: ObjectId (ref: User),
  images: [String],
  stock: Number,
  isUrgentSale: Boolean,
  urgentSaleDiscount: Number,
  createdAt: Date
}
```

### Order Collection
```javascript
{
  _id: ObjectId,
  customer: ObjectId (ref: User),
  items: [{
    product: ObjectId,
    quantity: Number,
    price: Number
  }],
  totalAmount: Number,
  status: ['pending', 'confirmed', 'shipped', 'delivered'],
  shippingAddress: Object,
  paymentStatus: String,
  createdAt: Date
}
```

---

## 🤝 Contributing

Contributions are what make the open source community amazing! Any contributions you make are **greatly appreciated**.

1. **Fork** the Project
2. **Create** your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your Changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the Branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for detailed guidelines.

---

## 📜 License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

---

## 🙏 Acknowledgments

- [React.js Documentation](https://reactjs.org/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Express.js Guide](https://expressjs.com/)
- [TailwindCSS](https://tailwindcss.com/)
- [Shields.io](https://shields.io/) for badges
- [Icons8](https://icons8.com/) for icons

---

## 👨‍💻 Author

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with-❤️-red.svg?style=for-the-badge"/>
</p>

<p align="center">
  <b>BCA Semester 6 Major Project</b><br>
  <i>Designed & Developed with passion</i>
</p>

<p align="center">
  <a href="https://github.com/VivekGhantiwala">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
  <a href="https://linkedin.com/in/vivek-ghantiwala">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
</p>

---

<p align="center">
  ⭐ Star this repository if you found it helpful! ⭐
</p>
