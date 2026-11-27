#  SnackFlow

### Full-Stack Sales, Customer, Product & Order Management System

SnackFlow is a full-stack business management application designed to simplify the management of **customers, products, orders, and order items** through a centralized and user-friendly dashboard.

The application combines a modern frontend with a REST API backend and relational database to provide an integrated platform for managing day-to-day sales and order operations.

---

## 🚀 Features

### 📊 Dashboard
- Centralized business overview
- Customer statistics
- Product statistics
- Order statistics
- Order item statistics
- Visual representation of business data

### 👥 Customer Management
- View customer records
- Add new customers
- Search and manage customer information
- Maintain customer contact details

### 📦 Product Management
- Manage product catalog
- Add and view products
- Manage product information
- Track product-related data

### 🛒 Order Management
- Create and manage orders
- Associate orders with customers
- Manage order items
- Track quantities and order information
- View detailed order records

### 📈 Analytics & Insights
- Business statistics
- Order-related insights
- Customer and product data visualization
- Centralized reporting through the dashboard

### 🔗 REST API
The application uses a FastAPI backend to provide API endpoints for communication between the frontend and database.

FastAPI also provides interactive API documentation through Swagger UI.

---

## 🏗️ System Architecture

```text
                    ┌──────────────────────┐
                    │      SnackFlow       │
                    │   React Frontend     │
                    └──────────┬───────────┘
                               │
                         REST API / JSON
                               │
                               ▼
                    ┌──────────────────────┐
                    │      FastAPI         │
                    │   Backend / API      │
                    └──────────┬───────────┘
                               │
                         SQLAlchemy ORM
                               │
                               ▼
                    ┌──────────────────────┐
                    │      PostgreSQL      │
                    │       Database       │
                    └──────────────────────┘
```

---

## 🛠️ Tech Stack

### Frontend
- React
- Vite
- JavaScript
- HTML5
- CSS3

### Backend
- Python
- FastAPI
- SQLAlchemy
- Pydantic

### Database
- PostgreSQL

### Development Tools
- Git
- GitHub
- VS Code
- Swagger / OpenAPI

---

## 📁 Project Structure

```text
SnackFlow/
│
├── backend/
│   ├── database/
│   ├── models/
│   ├── schemas/
│   ├── routes/
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── .env.example
├── README.md
└── seed_data.py
```

> The exact structure may vary depending on the current implementation.

---

## 🗄️ Database

SnackFlow uses PostgreSQL as its relational database.

The main entities include:

```text
Customers
    │
    └── Orders
           │
           └── Order Items
                    │
                    └── Products
```

The development dataset contains:

| Entity | Records |
|---|---:|
| Customers | 80 |
| Products | 60 |
| Orders | 100 |
| Order Items | 160 |

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/SnackFlow.git
cd SnackFlow
```

### 2. Create a Python virtual environment

```bash
py -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install backend dependencies

```bash
pip install -r backend\requirements.txt
```

### 4. Configure environment variables

Create a `.env` file based on `.env.example`.

Configure the PostgreSQL database connection and other required backend settings.

Example:

```env
DATABASE_URL=postgresql://username:password@localhost:5432/snackflow
```

### 5. Start the FastAPI backend

```bash
python -m uvicorn backend.main:app --reload
```

Backend:

```text
http://localhost:8000
```

Swagger API documentation:

```text
http://localhost:8000/docs
```

---

## 💻 Frontend Setup

Open a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:5173
```

---

## 🔄 Frontend–Backend Communication

SnackFlow follows a client-server architecture.

```text
React UI
   ↓
HTTP Request
   ↓
FastAPI REST API
   ↓
SQLAlchemy
   ↓
PostgreSQL
   ↓
Response
   ↓
React UI
```

This allows the frontend to interact with persistent database records through the backend API.

---

## 🔐 Environment Variables

Sensitive configuration should be stored in environment variables rather than directly inside the source code.

Example:

```env
DATABASE_URL=your_postgresql_connection_string
```

For deployment, configure these variables through the hosting platform rather than committing `.env` files to GitHub.

---

## 📡 API Documentation

FastAPI automatically provides interactive API documentation.

After starting the backend, open:

```text
http://localhost:8000/docs
```

The Swagger interface can be used to inspect and test the available SnackFlow API endpoints.

---

## 🧪 Testing

The application can be tested by verifying:

- Frontend loads successfully
- Backend API starts successfully
- Database connection works
- Customer records can be accessed
- Product records can be accessed
- Orders can be accessed
- Order items are correctly associated
- Frontend API requests receive backend responses
- Database changes persist correctly

---

## 🌐 Deployment

SnackFlow can be deployed using separate hosting services for the frontend and backend.

Recommended architecture:

```text
┌─────────────────────────┐
│      Vercel             │
│   React Frontend        │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│      Render             │
│   FastAPI Backend       │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐
│      PostgreSQL         │
│     Hosted Database     │
└─────────────────────────┘
```

Environment variables should be configured separately on each hosting platform.

---

## 🎯 Project Objectives

SnackFlow was developed with the following objectives:

- Build a complete full-stack business management application
- Provide centralized customer and product management
- Simplify order management
- Connect a modern frontend with a RESTful backend
- Store business data using a relational database
- Provide useful dashboard-level insights
- Demonstrate practical full-stack development skills

---

## 🔮 Future Enhancements

Potential improvements include:

- Role-based authentication and authorization
- Advanced sales forecasting
- Automated reports
- PDF invoice generation
- Excel/CSV exports
- Real-time notifications
- Advanced inventory management
- Cloud-based analytics
- Mobile application
- AI-powered sales and demand prediction

---

## 👩‍💻 Developer

**Janani M**

B.Tech Artificial Intelligence & Data Science  
Rajalakshmi Institute of Technology, Chennai

---

## ⭐ Project

If you find SnackFlow useful, consider giving the repository a ⭐ on GitHub.

---

### 📌 Note

SnackFlow is an academic/full-stack development project created to demonstrate practical implementation of frontend development, REST APIs, database management, and end-to-end application integration.
