# 💼 Admin Expense Management System

A comprehensive full-stack web application for managing business expenses with advanced reporting, analytics, and file management capabilities.

## 🚀 Features

### Core Functionality
- ✅ **JWT Authentication** - Secure admin login and registration
- ✅ **Expense Management** - Complete CRUD operations for expenses
- ✅ **Category Management** - Organize expenses with custom categories
- ✅ **File Upload** - Attach receipts/bills (PDF or images)
- ✅ **Advanced Filtering** - Filter by date range, category, payment mode
- ✅ **Search Functionality** - Quick search by vendor or description

### Dashboard & Analytics
- 📊 **Real-time Statistics** - Total, monthly, and yearly expense summaries
- 📈 **Interactive Charts** - Visualize expense trends with Recharts
- 🎯 **Category Distribution** - Pie charts and bar graphs for insights
- 💳 **Payment Mode Analysis** - Track spending across payment methods

### Reporting
- 📑 **Export to Excel (CSV)** - Download expense data in spreadsheet format
- 📄 **Export to PDF** - Generate printable expense reports
- 📅 **Monthly & Yearly Reports** - Pre-configured time range filters
- 🔍 **Custom Date Ranges** - Flexible reporting periods

## 🛠️ Technology Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **bcrypt** - Password hashing
- **Multer** - File upload handling

### Frontend
- **React.js** - UI framework
- **React Router** - Navigation
- **Axios** - HTTP client
- **Recharts** - Data visualization
- **Tailwind CSS** - Styling

## 📁 Project Structure

```
expense-management-system/
│
├── backend/
│   ├── config/
│   │   └── db.js                    # Database connection
│   ├── middleware/
│   │   └── auth.js                  # JWT authentication middleware
│   ├── models/
│   │   ├── User.js                  # User schema
│   │   ├── Expense.js               # Expense schema
│   │   └── Category.js              # Category schema
│   ├── routes/
│   │   ├── auth.js                  # Authentication routes
│   │   ├── expenses.js              # Expense routes
│   │   └── categories.js            # Category routes
│   ├── controllers/
│   │   ├── authController.js        # Auth logic
│   │   ├── expenseController.js     # Expense logic
│   │   └── categoryController.js    # Category logic
│   ├── uploads/                     # File upload directory
│   ├── .env                         # Environment variables
│   ├── server.js                    # Server entry point
│   └── package.json
│
├── frontend/
│   ├── public/
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Dashboard.js         # Main dashboard
│   │   │   ├── Login.js             # Login/Register page
│   │   │   ├── ExpenseList.js       # Expense listing
│   │   │   ├── ExpenseForm.js       # Add/Edit expense
│   │   │   ├── CategoryList.js      # Category listing
│   │   │   ├── CategoryForm.js      # Add/Edit category
│   │   │   ├── Reports.js           # Reporting page
│   │   │   ├── Navbar.js            # Navigation bar
│   │   │   └── ProtectedRoute.js    # Route protection
│   │   ├── services/
│   │   │   ├── api.js               # API configuration
│   │   │   └── auth.js              # Auth utilities
│   │   ├── utils/
│   │   │   └── exportUtils.js       # Export functions
│   │   ├── App.js                   # Main app component
│   │   ├── index.js                 # App entry point
│   │   └── App.css                  # Global styles
│   └── package.json
│
└── README.md
```

## 🔧 Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in backend directory:
```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/expense-management
JWT_SECRET=your_super_secret_jwt_key_here
NODE_ENV=development
```

4. Create uploads directory:
```bash
mkdir uploads
```

5. Start the backend server:
```bash
npm start
```

For development with auto-reload:
```bash
npm run dev
```

Backend will run on: **http://localhost:5000**

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

Frontend will run on: **http://localhost:3000**

## 🎯 Usage Guide

### First Time Setup

1. **Register an Admin Account**
   - Open http://localhost:3000
   - Click on "Register" tab
   - Enter your details (name, email, password)
   - Click "Register"

2. **Login**
   - Use your registered credentials to login
   - You'll be redirected to the dashboard

3. **Create Categories**
   - Navigate to "Categories" from the navbar
   - Click "+ Add Category"
   - Enter category details (name, color, budget limit)
   - Click "Create"

4. **Add Expenses**
   - Navigate to "Expenses"
   - Click "+ Add Expense"
   - Fill in expense details
   - Optionally upload a receipt
   - Click "Create"

### Managing Expenses

- **View All Expenses**: Navigate to Expenses page
- **Filter Expenses**: Use the filter options (date range, category, payment mode, search)
- **Edit Expense**: Click "Edit" button on any expense
- **Delete Expense**: Click "Delete" button (confirmation required)
- **View Receipt**: Click "View" link in the Receipt column

### Generating Reports

1. Navigate to "Reports" page
2. Select report type:
   - **Monthly Report**: Current month data
   - **Yearly Report**: Current year data
   - **Custom Range**: Select your own date range
3. Apply additional filters if needed
4. Export data:
   - **Excel**: Click "Export to Excel" for CSV download
   - **PDF**: Click "Export to PDF" for printable report

## 🔐 Security Features

- Password hashing using bcrypt
- JWT-based authentication
- Protected API routes
- Environment variables for sensitive data
- File upload validation (only images and PDFs)
- File size limits (5MB max)

## 📊 API Endpoints

### Authentication
```
POST   /api/auth/register     # Register admin
POST   /api/auth/login        # Login admin
GET    /api/auth/me           # Get current user (protected)
```

### Categories
```
GET    /api/categories        # Get all categories (protected)
POST   /api/categories        # Create category (protected)
GET    /api/categories/:id    # Get single category (protected)
PUT    /api/categories/:id    # Update category (protected)
DELETE /api/categories/:id    # Delete category (protected)
```

### Expenses
```
GET    /api/expenses          # Get all expenses with filters (protected)
POST   /api/expenses          # Create expense with file upload (protected)
GET    /api/expenses/:id      # Get single expense (protected)
PUT    /api/expenses/:id      # Update expense (protected)
DELETE /api/expenses/:id      # Delete expense (protected)
GET    /api/expenses/stats    # Get dashboard statistics (protected)
```

## 🎨 Features in Detail

### Dashboard
- **Statistics Cards**: Display total, monthly, and yearly expenses
- **Expense Trend Chart**: Line chart showing daily expenses over last 30 days
- **Category Distribution**: Pie chart showing spending by category
- **Payment Mode Stats**: Cards showing breakdown by payment method
- **Recent Expenses**: Table of 5 most recent transactions

### Expense Management
- Add/Edit/Delete expenses
- Upload receipts (images or PDFs)
- Filter by multiple criteria simultaneously
- Search by vendor name or description
- View total amount and transaction count

### Category Management
- Create custom categories
- Assign colors for visual identification
- Set budget limits (optional)
- View creation date and creator
- Cannot delete categories in use

### Reports & Analytics
- Multiple chart types for data visualization
- Category-wise breakdown with bar charts
- Payment mode distribution analysis
- Detailed expense table
- Export capabilities (CSV and PDF)
- Flexible date range selection

## 🚧 Troubleshooting

### Backend Issues

**MongoDB Connection Error**
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
Solution: Ensure MongoDB is running:
```bash
# Linux/Mac
sudo service mongod start

# Windows
net start MongoDB
```

**Port Already in Use**
```
Error: listen EADDRINUSE: address already in use :::5000
```
Solution: Change PORT in `.env` file or kill the process using port 5000

### Frontend Issues

**API Connection Error**
- Ensure backend is running on port 5000
- Check CORS settings in backend server.js
- Verify API_URL in frontend/src/services/api.js

**Login Issues**
- Clear browser localStorage
- Check browser console for errors
- Verify JWT_SECRET matches between requests

## 📈 Future Enhancements

- [ ] Multi-user support with role-based access
- [ ] Email notifications for budget alerts
- [ ] Recurring expense management
- [ ] Receipt OCR for automatic data entry
- [ ] Mobile app version
- [ ] Multi-currency support
- [ ] Advanced analytics dashboard
- [ ] Data backup and restore

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Developer

Created as a comprehensive expense management solution for businesses and organizations.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 📧 Support

For support, please create an issue in the repository or contact the development team.

---

**Note**: This is a development setup. For production deployment, additional security measures, environment configurations, and optimizations should be implemented.
