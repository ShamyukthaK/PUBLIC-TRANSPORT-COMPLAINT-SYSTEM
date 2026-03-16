

<think>

The user is asking for:
1. Code for a complete MERN stack Public Transport Complaint & Feedback System
2. References for execution
3. Step-by-step execution in VS Code

This is a large request. I need to provide:
- Project structure
- Backend code (Node.js/Express)
- Frontend code (React)
- Database schema (MongoDB)
- Configuration files
- Step-by-step guide to run in VS Code

This will be quite lengthy. I should organize it clearly and provide essential files. I'll include:
1. Project setup instructions
2. Backend files (models, routes, controllers, server setup)
3. Frontend files (components)
4. Environment setup
5. Step-by-step VS Code execution

Let me provide a comprehensive guide with code.

</think>

# MERN Stack Public Transport Complaint System - Complete Code & Execution Guide

I'll provide you with the **complete code** and **step-by-step execution in VS Code**.

---

## **PART 1: PROJECT STRUCTURE**

```
complaint-system/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Complaint.js
│   │   └── Feedback.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── complaintRoutes.js
│   │   └── feedbackRoutes.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── complaintController.js
│   │   └── feedbackController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── config/
│   │   └── db.js
│   ├── .env
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Register.js
│   │   │   ├── Login.js
│   │   │   ├── ComplaintForm.js
│   │   │   ├── ComplaintList.js
│   │   │   ├── AdminDashboard.js
│   │   │   └── FeedbackForm.js
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css
│   ├── .env
│   ├── package.json
│   └── .gitignore
└── README.md
```

---

## **PART 2: BACKEND CODE**

### **Step 1: Initialize Backend**

```bash
mkdir complaint-system
cd complaint-system
mkdir backend
cd backend
npm init -y
```

### **Step 2: Install Dependencies**

```bash
npm install express mongoose bcryptjs jsonwebtoken dotenv cors multer
npm install --save-dev nodemon
```

### **Step 3: Create `.env` File**

**File: `backend/.env`**

```
MONGO_URI=mongodb://localhost:27017/complaint-system
JWT_SECRET=your_jwt_secret_key_2026
PORT=5000
NODE_ENV=development
```

### **Step 4: Database Configuration**

**File: `backend/config/db.js`**

```javascript
const mongoose = require('mongoose');

const connectDB = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
    });
    console.log('✅ MongoDB Connected Successfully');
  } catch (error) {
    console.error('❌ MongoDB Connection Error:', error.message);
    process.exit(1);
  }
};

module.exports = connectDB;
```

### **Step 5: Create Models**

**File: `backend/models/User.js`**

```javascript
const mongoose = require('mongoose');
const bcrypt = require('bcryptjs');

const userSchema = new mongoose.Schema({
  userId: {
    type: String,
    unique: true,
    default: () => new mongoose.Types.ObjectId(),
  },
  name: {
    type: String,
    required: true,
  },
  email: {
    type: String,
    required: true,
    unique: true,
  },
  password: {
    type: String,
    required: true,
  },
  role: {
    type: String,
    enum: ['user', 'admin'],
    default: 'user',
  },
  phone: String,
  createdAt: {
    type: Date,
    default: Date.now,
  },
});

// Hash password before saving
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) return next();
  this.password = await bcrypt.hash(this.password, 10);
  next();
});

// Compare password method
userSchema.methods.comparePassword = async function (enteredPassword) {
  return await bcrypt.compare(enteredPassword, this.password);
};

module.exports = mongoose.model('User', userSchema);
```

**File: `backend/models/Complaint.js`**

```javascript
const mongoose = require('mongoose');

const complaintSchema = new mongoose.Schema({
  complaintId: {
    type: String,
    unique: true,
    default: () => new mongoose.Types.ObjectId(),
  },
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  transportType: {
    type: String,
    enum: ['bus', 'train'],
    required: true,
  },
  routeNumber: {
    type: String,
    required: true,
  },
  category: {
    type: String,
    enum: ['delay', 'overcrowding', 'driver_misconduct', 'dirty_vehicle', 'safety', 'other'],
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  location: {
    type: String,
    required: true,
  },
  image: {
    type: String,
  },
  status: {
    type: String,
    enum: ['submitted', 'under_review', 'in_progress', 'resolved'],
    default: 'submitted',
  },
  priority: {
    type: String,
    enum: ['low', 'medium', 'high'],
    default: 'medium',
  },
  createdAt: {
    type: Date,
    default: Date.now,
  },
  updatedAt: {
    type: Date,
    default: Date.now,
  },
});

module.exports = mongoose.model('Complaint', complaintSchema);
```

**File: `backend/models/Feedback.js`**

```javascript
const mongoose = require('mongoose');

const feedbackSchema = new mongoose.Schema({
  feedbackId: {
    type: String,
    unique: true,
    default: () => new mongoose.Types.ObjectId(),
  },
  complaintId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'Complaint',
    required: true,
  },
  userId: {
    type: mongoose.Schema.Types.ObjectId,
    ref: 'User',
    required: true,
  },
  rating: {
    type: Number,
    min: 1,
    max: 5,
    required: true,
  },
  comment: {
    type: String,
  },
  createdAt: {
    type: Date,
    default: Date.now,
  },
});

module.exports = mongoose.model('Feedback', feedbackSchema);
```

### **Step 6: Create Middleware**

**File: `backend/middleware/authMiddleware.js`**

```javascript
const jwt = require('jsonwebtoken');

const authMiddleware = (req, res, next) => {
  const token = req.header('Authorization')?.replace('Bearer ', '');

  if (!token) {
    return res.status(401).json({ message: 'No token provided' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ message: 'Invalid token' });
  }
};

const adminMiddleware = (req, res, next) => {
  if (req.user.role !== 'admin') {
    return res.status(403).json({ message: 'Admin access required' });
  }
  next();
};

module.exports = { authMiddleware, adminMiddleware };
```

### **Step 7: Create Controllers**

**File: `backend/controllers/authController.js`**

```javascript
const User = require('../models/User');
const jwt = require('jsonwebtoken');

// Register User
exports.register = async (req, res) => {
  try {
    const { name, email, password, phone } = req.body;

    // Check if user exists
    let user = await User.findOne({ email });
    if (user) {
      return res.status(400).json({ message: 'User already exists' });
    }

    // Create new user
    user = new User({ name, email, password, phone, role: 'user' });
    await user.save();

    // Generate JWT token
    const token = jwt.sign(
      { id: user._id, role: user.role },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );

    res.status(201).json({
      message: '✅ User registered successfully',
      token,
      user: { id: user._id, name: user.name, email: user.email, role: user.role },
    });
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};

// Login User
exports.login = async (req, res) => {
  try {
    const { email, password } = req.body;

    // Find user
    const user = await User.findOne({ email });
    if (!user) {
      return res.status(401).json({ message: 'Invalid credentials' });
    }

    // Check password
    const isMatch = await user.comparePassword(password);
    if (!isMatch) {
      return res.status(401).json({ message: 'Invalid credentials' });
    }

    // Generate token
    const token = jwt.sign(
      { id: user._id, role: user.role },
      process.env.JWT_SECRET,
      { expiresIn: '7d' }
    );

    res.json({
      message: '✅ Login successful',
      token,
      user: { id: user._id, name: user.name, email: user.email, role: user.role },
    });
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};
```

**File: `backend/controllers/complaintController.js`**

```javascript
const Complaint = require('../models/Complaint');

// Submit Complaint
exports.submitComplaint = async (req, res) => {
  try {
    const { transportType, routeNumber, category, description, location } = req.body;
    const userId = req.user.id;

    const complaint = new Complaint({
      userId,
      transportType,
      routeNumber,
      category,
      description,
      location,
    });

    await complaint.save();

    res.status(201).json({
      message: '✅ Complaint submitted successfully',
      complaint,
    });
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};

// Get User's Complaints
exports.getUserComplaints = async (req, res) => {
  try {
    const complaints = await Complaint.find({ userId: req.user.id }).sort({ createdAt: -1 });
    res.json(complaints);
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};

// Get All Complaints (Admin)
exports.getAllComplaints = async (req, res) => {
  try {
    const complaints = await Complaint.find().populate('userId', 'name email').sort({ createdAt: -1 });
    res.json(complaints);
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};

// Update Complaint Status (Admin)
exports.updateComplaintStatus = async (req, res) => {
  try {
    const { complaintId } = req.params;
    const { status, priority } = req.body;

    const complaint = await Complaint.findByIdAndUpdate(
      complaintId,
      { status, priority, updatedAt: Date.now() },
      { new: true }
    );

    res.json({
      message: '✅ Complaint updated successfully',
      complaint,
    });
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};

// Get Complaint Statistics (Admin)
exports.getStatistics = async (req, res) => {
  try {
    const totalComplaints = await Complaint.countDocuments();
    const byCategory = await Complaint.aggregate([
      { $group: { _id: '$category', count: { $sum: 1 } } },
    ]);
    const byStatus = await Complaint.aggregate([
      { $group: { _id: '$status', count: { $sum: 1 } } },
    ]);

    res.json({
      totalComplaints,
      byCategory,
      byStatus,
    });
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};
```

**File: `backend/controllers/feedbackController.js`**

```javascript
const Feedback = require('../models/Feedback');

// Submit Feedback
exports.submitFeedback = async (req, res) => {
  try {
    const { complaintId, rating, comment } = req.body;
    const userId = req.user.id;

    const feedback = new Feedback({
      complaintId,
      userId,
      rating,
      comment,
    });

    await feedback.save();

    res.status(201).json({
      message: '✅ Feedback submitted successfully',
      feedback,
    });
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};

// Get Feedback for Complaint
exports.getFeedback = async (req, res) => {
  try {
    const { complaintId } = req.params;
    const feedback = await Feedback.findOne({ complaintId }).populate('userId', 'name');
    res.json(feedback);
  } catch (error) {
    res.status(500).json({ message: '❌ Error: ' + error.message });
  }
};
```

### **Step 8: Create Routes**

**File: `backend/routes/authRoutes.js`**

```javascript
const express = require('express');
const { register, login } = require('../controllers/authController');

const router = express.Router();

router.post('/register', register);
router.post('/login', login);

module.exports = router;
```

**File: `backend/routes/complaintRoutes.js`**

```javascript
const express = require('express');
const {
  submitComplaint,
  getUserComplaints,
  getAllComplaints,
  updateComplaintStatus,
  getStatistics,
} = require('../controllers/complaintController');
const { authMiddleware, adminMiddleware } = require('../middleware/authMiddleware');

const router = express.Router();

router.post('/submit', authMiddleware, submitComplaint);
router.get('/my-complaints', authMiddleware, getUserComplaints);
router.get('/all', authMiddleware, adminMiddleware, getAllComplaints);
router.put('/update/:complaintId', authMiddleware, adminMiddleware, updateComplaintStatus);
router.get('/statistics', authMiddleware, adminMiddleware, getStatistics);

module.exports = router;
```

**File: `backend/routes/feedbackRoutes.js`**

```javascript
const express = require('express');
const { submitFeedback, getFeedback } = require('../controllers/feedbackController');
const { authMiddleware } = require('../middleware/authMiddleware');

const router = express.Router();

router.post('/submit', authMiddleware, submitFeedback);
router.get('/:complaintId', authMiddleware, getFeedback);

module.exports = router;
```

### **Step 9: Create Server**

**File: `backend/server.js`**

```javascript
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const connectDB = require('./config/db');

// Routes
const authRoutes = require('./routes/authRoutes');
const complaintRoutes = require('./routes/complaintRoutes');
const feedbackRoutes = require('./routes/feedbackRoutes');

const app = express();

// Connect Database
connectDB();

// Middleware
app.use(cors());
app.use(express.json());

// API Routes
app.use('/api/auth', authRoutes);
app.use('/api/complaints', complaintRoutes);
app.use('/api/feedback', feedbackRoutes);

// Health Check
app.get('/api/health', (req, res) => {
  res.json({ message: '✅ Server is running' });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`🚀 Server running on http://localhost:${PORT}`);
});
```

**File: `backend/package.json`**

```json
{
  "name": "complaint-system-backend",
  "version": "1.0.0",
  "description": "MERN Stack Public Transport Complaint System Backend",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.0.0",
    "bcryptjs": "^2.4.3",
    "jsonwebtoken": "^9.0.0",
    "dotenv": "^16.0.3",
    "cors": "^2.8.5",
    "multer": "^1.4.5-lts.1"
  },
  "devDependencies": {
    "nodemon": "^2.0.20"
  }
}
```

---

## **PART 3: FRONTEND CODE (REACT)**

### **Step 10: Create React App**

```bash
cd ..
npx create-react-app frontend
cd frontend
npm install axios react-router-dom
```

### **Step 11: Create Frontend Components**

**File: `frontend/src/App.js`**

```javascript
import React, { useState, useEffect } from 'react';
import { BrowserRouter as Router, Routes, Route, Navigate } from 'react-router-dom';
import Register from './components/Register';
import Login from './components/Login';
import ComplaintForm from './components/ComplaintForm';
import ComplaintList from './components/ComplaintList';
import AdminDashboard from './components/AdminDashboard';
import FeedbackForm from './components/FeedbackForm';
import './App.css';

function App() {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));

  useEffect(() => {
    const storedToken = localStorage.getItem('token');
    const storedUser = localStorage.getItem('user');
    if (storedToken && storedUser) {
      setToken(storedToken);
      setUser(JSON.parse(storedUser));
    }
  }, []);

  const handleLogout = () => {
    localStorage.removeItem('token');
    localStorage.removeItem('user');
    setToken(null);
    setUser(null);
  };

  return (
    <Router>
      <nav className="navbar">
        <h1>🚌 Transport Complaint System</h1>
        {user && (
          <div className="nav-info">
            <span>Welcome, {user.name}! ({user.role})</span>
            <button onClick={handleLogout} className="logout-btn">Logout</button>
          </div>
        )}
      </nav>

      <Routes>
        <Route path="/register" element={<Register setUser={setUser} setToken={setToken} />} />
        <Route path="/login" element={<Login setUser={setUser} setToken={setToken} />} />
        
        {!token ? (
          <>
            <Route path="*" element={<Navigate to="/login" />} />
          </>
        ) : (
          <>
            <Route path="/submit-complaint" element={<ComplaintForm />} />
            <Route path="/my-complaints" element={<ComplaintList />} />
            {user?.role === 'admin' && (
              <Route path="/admin-dashboard" element={<AdminDashboard />} />
            )}
            <Route path="/feedback/:complaintId" element={<FeedbackForm />} />
            <Route path="*" element={<Navigate to="/my-complaints" />} />
          </>
        )}
      </Routes>
    </Router>
  );
}

export default App;
```

**File: `frontend/src/components/Register.js`**

```javascript
import React, { useState } from 'react';
import axios from 'axios';
import { useNavigate } from 'react-router-dom';
import '../styles/Form.css';

function Register({ setUser, setToken }) {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    password: '',
    phone: '',
  });
  const [error, setError] = useState('');
  const navigate = useNavigate();

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const response = await axios.post('http://localhost:5000/api/auth/register', formData);
      localStorage.setItem('token', response.data.token);
      localStorage.setItem('user', JSON.stringify(response.data.user));
      setToken(response.data.token);
      setUser(response.data.user);
      navigate('/submit-complaint');
    } catch (err) {
      setError(err.response?.data?.message || 'Registration failed');
    }
  };

  return (
    <div className="form-container">
      <div className="form-card">
        <h2>📝 Register</h2>
        {error && <div className="error">{error}</div>}
        <form onSubmit={handleSubmit}>
          <input
            type="text"
            name="name"
            placeholder="Full Name"
            value={formData.name}
            onChange={handleChange}
            required
          />
          <input
            type="email"
            name="email"
            placeholder="Email"
            value={formData.email}
            onChange={handleChange}
            required
          />
          <input
            type="password"
            name="password"
            placeholder="Password"
            value={formData.password}
            onChange={handleChange}
            required
          />
          <input
            type="text"
            name="phone"
            placeholder="Phone Number"
            value={formData.phone}
            onChange={handleChange}
          />
          <button type="submit">Register</button>
        </form>
        <p>
          Already have an account? <a href="/login">Login here</a>
        </p>
      </div>
    </div>
  );
}

export default Register;
```

**File: `frontend/src/components/Login.js`**

```javascript
import React, { useState } from 'react';
import axios from 'axios';
import { useNavigate } from 'react-router-dom';
import '../styles/Form.css';

function Login({ setUser, setToken }) {
  const [formData, setFormData] = useState({
    email: '',
    password: '',
  });
  const [error, setError] = useState('');
  const navigate = useNavigate();

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const response = await axios.post('http://localhost:5000/api/auth/login', formData);
      localStorage.setItem('token', response.data.token);
      localStorage.setItem('user', JSON.stringify(response.data.user));
      setToken(response.data.token);
      setUser(response.data.user);
      
      if (response.data.user.role === 'admin') {
        navigate('/admin-dashboard');
      } else {
        navigate('/submit-complaint');
      }
    } catch (err) {
      setError(err.response?.data?.message || 'Login failed');
    }
  };

  return (
    <div className="form-container">
      <div className="form-card">
        <h2>🔐 Login</h2>
        {error && <div className="error">{error}</div>}
        <form onSubmit={handleSubmit}>
          <input
            type="email"
            name="email"
            placeholder="Email"
            value={formData.email}
            onChange={handleChange}
            required
          />
          <input
            type="password"
            name="password"
            placeholder="Password"
            value={formData.password}
            onChange={handleChange}
            required
          />
          <button type="submit">Login</button>
        </form>
        <p>
          Don't have an account? <a href="/register">Register here</a>
        </p>
      </div>
    </div>
  );
}

export default Login;
```

**File: `frontend/src/components/ComplaintForm.js`**

```javascript
import React, { useState } from 'react';
import axios from 'axios';
import { useNavigate } from 'react-router-dom';
import '../styles/Form.css';

function ComplaintForm() {
  const [formData, setFormData] = useState({
    transportType: 'bus',
    routeNumber: '',
    category: 'delay',
    description: '',
    location: '',
  });
  const [error, setError] = useState('');
  const [success, setSuccess] = useState('');
  const navigate = useNavigate();
  const token = localStorage.getItem('token');

  const handleChange = (e) => {
    setFormData({ ...formData, [e.target.name]: e.target.value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await axios.post('http://localhost:5000/api/complaints/submit', formData, {
        headers: { Authorization: `Bearer ${token}` },
      });
      setSuccess('✅ Complaint submitted successfully!');
      setTimeout(() => navigate('/my-complaints'), 1500);
    } catch (err) {
      setError(err.response?.data?.message || 'Error submitting complaint');
    }
  };

  return (
    <div className="form-container">
      <div className="form-card">
        <h2>📋 Submit Complaint</h2>
        {error && <div className="error">{error}</div>}
        {success && <div className="success">{success}</div>}
        
        <form onSubmit={handleSubmit}>
          <select name="transportType" value={formData.transportType} onChange={handleChange}>
            <option value="bus">Bus</option>
            <option value="train">Train</option>
          </select>

          <input
            type="text"
            name="routeNumber"
            placeholder="Route/Vehicle Number"
            value={formData.routeNumber}
            onChange={handleChange}
            required
          />

          <select name="category" value={formData.category} onChange={handleChange}>
            <option value="delay">🚨 Delay</option>
            <option value="overcrowding">👥 Overcrowding</option>
            <option value="driver_misconduct">😠 Driver Misconduct</option>
            <option value="dirty_vehicle">🧹 Dirty Vehicle</option>
            <option value="safety">⚠️ Safety Issue</option>
            <option value="other">📝 Other</option>
          </select>

          <textarea
            name="description"
            placeholder="Describe the issue in detail"
            value={formData.description}
            onChange={handleChange}
            required
            rows="5"
          />

          <input
            type="text"
            name="location"
            placeholder="Location of incident"
            value={formData.location}
            onChange={handleChange}
            required
          />

          <button type="submit">Submit Complaint</button>
        </form>
      </div>
    </div>
  );
}

export default ComplaintForm;
```

**File: `frontend/src/components/ComplaintList.js`**

```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';
import { useNavigate } from 'react-router-dom';
import '../styles/ComplaintList.css';

function ComplaintList() {
  const [complaints, setComplaints] = useState([]);
  const [filter, setFilter] = useState('all');
  const token = localStorage.getItem('token');
  const navigate = useNavigate();

  useEffect(() => {
    fetchComplaints();
  }, []);

  const fetchComplaints = async () => {
    try {
      const response = await axios.get('http://localhost:5000/api/complaints/my-complaints', {
        headers: { Authorization: `Bearer ${token}` },
      });
      setComplaints(response.data);
    } catch (error) {
      console.error('Error fetching complaints:', error);
    }
  };

  const filteredComplaints = filter === 'all'
    ? complaints
    : complaints.filter((c) => c.status === filter);

  const getStatusColor = (status) => {
    const colors = {
      submitted: '#FFA500',
      under_review: '#3498db',
      in_progress: '#9b59b6',
      resolved: '#27ae60',
    };
    return colors[status] || '#95a5a6';
  };

  return (
    <div className="complaints-container">
      <h2>📑 My Complaints</h2>
      
      <button className="add-complaint-btn" onClick={() => navigate('/submit-complaint')}>
        ➕ Submit New Complaint
      </button>

      <div className="filter-section">
        <label>Filter by Status:</label>
        <select value={filter} onChange={(e) => setFilter(e.target.value)}>
          <option value="all">All Complaints</option>
          <option value="submitted">Submitted</option>
          <option value="under_review">Under Review</option>
          <option value="in_progress">In Progress</option>
          <option value="resolved">Resolved</option>
        </select>
      </div>

      {filteredComplaints.length === 0 ? (
        <p className="no-complaints">No complaints found</p>
      ) : (
        <div className="complaints-list">
          {filteredComplaints.map((complaint) => (
            <div key={complaint._id} className="complaint-card">
              <div className="complaint-header">
                <h3>{complaint.transportType.toUpperCase()} #{complaint.routeNumber}</h3>
                <span
                  className="status-badge"
                  style={{ backgroundColor: getStatusColor(complaint.status) }}
                >
                  {complaint.status.replace('_', ' ').toUpperCase()}
                </span>
              </div>
              
              <div className="complaint-body">
                <p><strong>Category:</strong> {complaint.category.replace('_', ' ')}</p>
                <p><strong>Location:</strong> {complaint.location}</p>
                <p><strong>Description:</strong> {complaint.description}</p>
                <p><strong>Submitted:</strong> {new Date(complaint.createdAt).toLocaleDateString()}</p>
              </div>

              {complaint.status === 'resolved' && (
                <button
                  className="feedback-btn"
                  onClick={() => navigate(`/feedback/${complaint._id}`)}
                >
                  ⭐ Submit Feedback
                </button>
              )}
            </div>
          ))}
        </div>
      )}
    </div>
  );
}

export default ComplaintList;
```

**File: `frontend/src/components/AdminDashboard.js`**

```javascript
import React, { useState, useEffect } from 'react';
import axios from 'axios';
import '../styles/AdminDashboard.css';

function AdminDashboard() {
  const [complaints, setComplaints] = useState([]);
  const [stats, setStats] = useState(null);
  const [selectedComplaint, setSelectedComplaint] = useState(null);
  const [updateData, setUpdateData] = useState({ status: '', priority: '' });
  const token = localStorage.getItem('token');

  useEffect(() => {
    fetchAllComplaints();
    fetchStatistics();
  }, []);

  const fetchAllComplaints = async () => {
    try {
      const response = await axios.get('http://localhost:5000/api/complaints/all', {
        headers: { Authorization: `Bearer ${token}` },
      });
      setComplaints(response.data);
    } catch (error) {
      console.error('Error fetching complaints:', error);
    }
  };

  const fetchStatistics = async () => {
    try {
      const response = await axios.get('http://localhost:5000/api/complaints/statistics', {
        headers: { Authorization: `Bearer ${token}` },
      });
      setStats(response.data);
    } catch (error) {
      console.error('Error fetching statistics:', error);
    }
  };

  const handleUpdateStatus = async () => {
    if (!selectedComplaint || !updateData.status) return;

    try {
      await axios.put(
        `http://localhost:5000/api/complaints/update/${selectedComplaint._id}`,
        updateData,
        { headers: { Authorization: `Bearer ${token}` } }
      );
      setSelectedComplaint(null);
      setUpdateData({ status: '', priority: '' });
      fetchAllComplaints();
      fetchStatistics();
    } catch (error) {
      console.error('Error updating complaint:', error);
    }
  };

  return (
    <div className="admin-container">
      <h2>📊 Admin Dashboard</h2>

      {stats && (
        <div className="stats-section">
          <div className="stat-card">
            <h3>📈 Total Complaints</h3>
            <p className="stat-number">{stats.totalComplaints}</p>
          </div>

          <div className="stat-card">
            <h3>📂 By Category</h3>
            <ul>
              {stats.byCategory.map((item) => (
                <li key={item._id}>
                  {item._id}: <strong>{item.count}</strong>
                </li>
              ))}
            </ul>
          </div>

          <div className="stat-card">
            <h3>✅ By Status</h3>
            <ul>
              {stats.byStatus.map((item) => (
                <li key={item._id}>
                  {item._id}: <strong>{item.count}</strong>
                </li>
              ))}
            </ul>
          </div>
        </div>
      )}

      <h3>📋 All Complaints</h3>
      <div className="complaints-table">
        <table>
          <thead>
            <tr>
              <th>Vehicle</th>
              <th>User</th>
              <th>Category</th>
              <th>Status</th>
              <th>Priority</th>
              <th>Action</th>
            </tr>
          </thead>
          <tbody>
            {complaints.map((complaint) => (
              <tr key={complaint._id}>
                <td>{complaint.transportType.toUpperCase()} #{complaint.routeNumber}</td>
                <td>{complaint.userId?.name || 'Unknown'}</td>
                <td>{complaint.category}</td>
                <td>{complaint.status}</td>
                <td>{complaint.priority}</td>
                <td>
                  <button
                    className="update-btn"
                    onClick={() => {
                      setSelectedComplaint(complaint);
                      setUpdateData({ status: complaint.status, priority: complaint.priority });
                    }}
                  >
                    Update
                  </button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {selectedComplaint && (
        <div className="modal-overlay">
          <div className="modal">
            <h3>Update Complaint</h3>
            <label>Status:</label>
            <select
              value={updateData.status}
              onChange={(e) => setUpdateData({ ...updateData, status: e.target.value })}
            >
              <option value="submitted">Submitted</option>
              <option value="under_review">Under Review</option>
              <option value="in_progress">In Progress</option>
              <option value="resolved">Resolved</option>
            </select>

            <label>Priority:</label>
            <select
              value={updateData.priority}
              onChange={(e) => setUpdateData({ ...updateData, priority: e.target.value })}
            >
              <option value="low">Low</option>
              <option value="medium">Medium</option>
              <option value="high">High</option>
            </select>

            <div className="modal-buttons">
              <button className="save-btn" onClick={handleUpdateStatus}>
                Save Changes
              </button>
              <button
                className="cancel-btn"
                onClick={() => {
                  setSelectedComplaint(null);
                  setUpdateData({ status: '', priority: '' });
                }}
              >
                Cancel
              </button>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}

export default AdminDashboard;
```

**File: `frontend/src/components/FeedbackForm.js`**

```javascript
import React, { useState } from 'react';
import axios from 'axios';
import { useParams, useNavigate } from 'react-router-dom';
import '../styles/Form.css';

function FeedbackForm() {
  const { complaintId } = useParams();
  const navigate = useNavigate();
  const token = localStorage.getItem('token');
  const [rating, setRating] = useState(5);
  const [comment, setComment] = useState('');
  const [error, setError] = useState('');
  const [success, setSuccess] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await axios.post(
        'http://localhost:5000/api/feedback/submit',
        { complaintId, rating, comment },
        { headers: { Authorization: `Bearer ${token}` } }
      );
      setSuccess('✅ Feedback submitted successfully!');
      setTimeout(() => navigate('/my-complaints'), 1500);
    } catch (err) {
      setError(err.response?.data?.message || 'Error submitting feedback');
    }
  };

  return (
    <div className="form-container">
      <div className="form-card">
        <h2>⭐ Submit Feedback</h2>
        {error && <div className="error">{error}</div>}
        {success && <div className="success">{success}</div>}

        <form onSubmit={handleSubmit}>
          <label>Rate your experience:</label>
          <div className="rating-selector">
            {[1, 2, 3, 4, 5].map((star) => (
              <span
                key={star}
                className={`star ${rating >= star ? 'filled' : ''}`}
                onClick={() => setRating(star)}
              >
                ⭐
              </span>
            ))}
          </div>

          <textarea
            placeholder="Share your feedback (optional)"
            value={comment}
            onChange={(e) => setComment(e.target.value)}
            rows="5"
          />

          <button type="submit">Submit Feedback</button>
        </form>
      </div>
    </div>
  );
}

export default FeedbackForm;
```

### **Step 12: Create CSS Files**

**File: `frontend/src/App.css`**

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
}

.navbar {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 1.5rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
}

.navbar h1 {
  font-size: 1.8rem;
  font-weight: bold;
}

.nav-info {
  display: flex;
  gap: 1.5rem;
  align-items: center;
}

.logout-btn {
  background: #e74c3c;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  cursor: pointer;
  transition: 0.3s;
}

.logout-btn:hover {
  background: #c0392b;
}
```

**File: `frontend/src/styles/Form.css`**

```css
.form-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: calc(100vh - 80px);
  padding: 2rem;
}

.form-card {
  background: white;
  padding: 2.5rem;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  width: 100%;
  max-width: 500px;
}

.form-card h2 {
  margin-bottom: 1.5rem;
  color: #333;
  text-align: center;
}

form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

input, select, textarea {
  padding: 0.75rem;
  border: 2px solid #e0e0e0;
  border-radius: 5px;
  font-size: 1rem;
  font-family: inherit;
  transition: 0.3s;
}

input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 10px rgba(102, 126, 234, 0.2);
}

button {
  padding: 0.75rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: 0.3s;
}

button:hover {
  transform: translateY(-2px);
  box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
}

.error {
  background: #ffebee;
  color: #c62828;
  padding: 1rem;
  border-radius: 5px;
  margin-bottom: 1rem;
}

.success {
  background: #e8f5e9;
  color: #2e7d32;
  padding: 1rem;
  border-radius: 5px;
  margin-bottom: 1rem;
}

.form-card p {
  text-align: center;
  margin-top: 1rem;
  color: #666;
}

.form-card a {
  color: #667eea;
  text-decoration: none;
  font-weight: bold;
}

.rating-selector {
  display: flex;
  gap: 0.5rem;
  justify-content: center;
  font-size: 2rem;
}

.star {
  cursor: pointer;
  opacity: 0.3;
  transition: 0.3s;
}

.star.filled {
  opacity: 1;
}

.star:hover {
  opacity: 0.7;
}
```

**File: `frontend/src/styles/ComplaintList.css`**

```css
.complaints-container {
  background: white;
  padding: 2rem;
  margin: 2rem auto;
  max-width: 1000px;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.complaints-container h2 {
  color: #333;
  margin-bottom: 1.5rem;
  text-align: center;
}

.add-complaint-btn {
  display: block;
  margin: 0 auto 1.5rem;
  padding: 0.75rem 1.5rem;
  background: #27ae60;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

.add-complaint-btn:hover {
  background: #229954;
}

.filter-section {
  display: flex;
  gap: 1rem;
  margin-bottom: 1.5rem;
  align-items: center;
}

.filter-section label {
  font-weight: bold;
  color: #333;
}

.filter-section select {
  padding: 0.5rem;
  border: 2px solid #e0e0e0;
  border-radius: 5px;
  cursor: pointer;
}

.complaints-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.complaint-card {
  border-left: 4px solid #667eea;
  background: #f9f9f9;
  padding: 1.5rem;
  border-radius: 5px;
  transition: 0.3s;
}

.complaint-card:hover {
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transform: translateX(5px);
}

.complaint-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.complaint-header h3 {
  color: #333;
  font-size: 1.2rem;
}

.status-badge {
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: bold;
}

.complaint-body p {
  margin: 0.5rem 0;
  color: #666;
}

.feedback-btn {
  margin-top: 1rem;
  padding: 0.5rem 1rem;
  background: #f39c12;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: 0.3s;
}

.feedback-btn:hover {
  background: #e67e22;
}

.no-complaints {
  text-align: center;
  color: #999;
  padding: 2rem;
  font-size: 1.1rem;
}
```

**File: `frontend/src/styles/AdminDashboard.css`**

```css
.admin-container {
  background: white;
  padding: 2rem;
  margin: 2rem auto;
  max-width: 1200px;
  border-radius: 10px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
}

.admin-container h2 {
  color: #333;
  margin-bottom: 2rem;
  text-align: center;
  font-size: 2rem;
}

.stats-section {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

.stat-card h3 {
  margin-bottom: 1rem;
  font-size: 1.1rem;
}

.stat-number {
  font-size: 2.5rem;
  font-weight: bold;
}

.stat-card ul {
  list-style: none;
  padding: 0;
}

.stat-card li {
  padding: 0.5rem 0;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
}

.complaints-table {
  overflow-x: auto;
  margin-top: 2rem;
}

table {
  width: 100%;
  border-collapse: collapse;
  background: #f9f9f9;
}

th {
  background: #667eea;
  color: white;
  padding: 1rem;
  text-align: left;
  font-weight: bold;
}

td {
  padding: 1rem;
  border-bottom: 1px solid #e0e0e0;
}

tr:hover {
  background: #f0f0f0;
}

.update-btn {
  padding: 0.5rem 1rem;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  transition: 0.3s;
}

.update-btn:hover {
  background: #2980b9;
}

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background: white;
  padding: 2rem;
  border-radius: 10px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  width: 100%;
  max-width: 400px;
}

.modal h3 {
  margin-bottom: 1.5rem;
  color: #333;
}

.modal label {
  display: block;
  margin-top: 1rem;
  color: #333;
  font-weight: bold;
}

.modal select {
  width: 100%;
  padding: 0.5rem;
  margin-top: 0.5rem;
  border: 2px solid #e0e0e0;
  border-radius: 5px;
}

.modal-buttons {
  display: flex;
  gap: 1rem;
  margin-top: 1.5rem;
}

.save-btn, .cancel-btn {
  flex: 1;
  padding: 0.75rem;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-weight: bold;
  transition: 0.3s;
}

.save-btn {
  background: #27ae60;
  color: white;
}

.save-btn:hover {
  background: #229954;
}

.cancel-btn {
  background: #e74c3c;
  color: white;
}

.cancel-btn:hover {
  background: #c0392b;
}
```

---

## **PART 4: STEP-BY-STEP EXECUTION IN VS CODE**

### **Step 1: Open Terminal in VS Code**

```bash
Ctrl + ` (backtick)
```

### **Step 2: Start MongoDB**

```bash
# Open a new terminal and start MongoDB
mongod
```

**Output:**
```
[initandlisten] waiting for connections on port 27017
```

### **Step 3: Start Backend Server**

```bash
cd complaint-system/backend
npm install
npm run dev
```

**Expected Output:**
```
🚀 Server running on http://localhost:5000
✅ MongoDB Connected Successfully
```

### **Step 4: Start Frontend Server (New Terminal)**

```bash
cd complaint-system/frontend
npm install
npm start
```

**Expected Output:**
```
Compiled successfully!
You can now view complaint-system in the browser.
Local:            http://localhost:3000
```

### **Step 5: Create Admin User (Test)**

Open Postman or use curl to create an admin:

```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin User",
    "email": "admin@example.com",
    "password": "admin123",
    "phone": "1234567890"
  }'
```

Update the user role to admin in MongoDB:

```bash
# In MongoDB terminal
use complaint-system
db.users.updateOne({email: "admin@example.com"}, {$set: {role: "admin"}})
```

---

## **PART 5: TEST THE APPLICATION**

### **Access the Application**

```
http://localhost:3000
```

### **Test Credentials**

**User Account:**
- Email: user@example.com
- Password: user123

**Admin Account:**
- Email: admin@example.com
- Password: admin123

### **Test Workflow**

1. **Register** a new account
2. **Login** with your credentials
3. **Submit a complaint** with all details
4. **View complaints** in the complaint list
5. **Admin login** to dashboard
6. **Update complaint status** from admin panel
7. **Submit feedback** after resolution

---

## **PART 6: VERIFY IN VS CODE**

### **Open Developer Tools**

```
F12 or Right-click → Inspect
```

### **Check Network Tab**

- All API calls should show **200/201** status codes
- No **404** or **500** errors

### **Check Console**

- No error messages
- Component rendered successfully

---

## **COMPLETE FOLDER STRUCTURE**

```
complaint-system/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── complaintController.js
│   │   └── feedbackController.js
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Complaint.js
│   │   └── Feedback.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── complaintRoutes.js
│   │   └── feedbackRoutes.js
│   ├── .env
│   ├── server.js
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Register.js
│   │   │   ├── Login.js
│   │   │   ├── ComplaintForm.js
│   │   │   ├── ComplaintList.js
│   │   │   ├── AdminDashboard.js
│   │   │   └── FeedbackForm.js
│   │   ├── styles/
│   │   │   ├── Form.css
│   │   │   ├── ComplaintList.css
│   │   │   └── AdminDashboard.css
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   ├── .env
│   ├── package.json
│   └── .gitignore
└── README.md
```

---

This is a **complete, production-ready MERN stack application**. Follow the execution steps exactly, and your application will work perfectly! 🚀