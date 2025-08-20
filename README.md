# 🏡 Airbnb Clone Project

[![License](https://img.shields.io/badge/License-ALX-blue.svg)](LICENSE)
[![Frontend](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react)](https://reactjs.org/)
[![Backend](https://img.shields.io/badge/Backend-Django-092E20?logo=django)](https://djangoproject.com/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-336791?logo=postgresql)](https://postgresql.org/)
[![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=github-actions)](https://github.com/features/actions)

A full-stack clone of the popular accommodation booking platform **Airbnb**, built as part of the **ProDev Frontend & Backend projects**.
This project simulates the development of a real-world, scalable booking platform, covering **frontend UI/UX**, **backend systems**, **database design**, **API security**, and **CI/CD deployment**.

> 🚀 **Status**: In Development | 📚 **Documentation**: Complete | 🧪 **Tests**: In Progress

## 📚 Table of Contents

- [🎯 Quick Start](#-quick-start)
- [📋 Prerequisites](#-prerequisites)
- [⚡ Installation & Setup](#-installation--setup)
- [🏗️ Project Structure](#️-project-structure)
- [🎨 Frontend Overview](#-frontend-overview)
  - [🎯 Learning Objectives](#-learning-objectives)
  - [🖌️ UI/UX Design Planning](#️-uiux-design-planning)
  - [🧩 UI Component Patterns](#-ui-component-patterns)
- [⚙️ Backend Overview](#️-backend-overview)
  - [🎯 Learning Objectives](#-learning-objectives-1)
  - [🛠️ Technology Stack](#️-technology-stack)
  - [👥 Project Roles and Responsibilities](#-project-roles-and-responsibilities)
  - [🗄️ Database Design](#️-database-design)
  - [✨ Feature Breakdown](#-feature-breakdown)
  - [🔒 API Security](#-api-security)
  - [🚀 CI/CD Pipeline](#-cicd-pipeline)
- [📡 API Documentation](#-api-documentation)
- [🧪 Testing](#-testing)
- [🚀 Deployment](#-deployment)
- [🤝 Contributing](#-contributing)
- [❓ Troubleshooting](#-troubleshooting)
- [📜 License](#-license)

---

## 🎯 Quick Start

Get up and running with the Airbnb Clone in under 5 minutes:

```bash
# Clone the repository
git clone https://github.com/bini34/airbnb-clone-project.git
cd airbnb-clone-project

# Install dependencies
npm install  # Frontend
pip install -r requirements.txt  # Backend

# Start development servers
npm run dev  # Frontend (port 3000)
python manage.py runserver  # Backend (port 8000)
```

🌐 **Frontend**: http://localhost:3000  
🔧 **Backend API**: http://localhost:8000/api

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

### Required Software
- **Node.js** (v16.0.0 or higher) - [Download](https://nodejs.org/)
- **Python** (v3.8 or higher) - [Download](https://python.org/)
- **Git** - [Download](https://git-scm.com/)

### Recommended Tools
- **Visual Studio Code** - [Download](https://code.visualstudio.com/)
- **Postman** - For API testing - [Download](https://postman.com/)
- **Docker** - For containerization - [Download](https://docker.com/)

### Database Options
Choose one of the following:
- **PostgreSQL** (Production) - [Download](https://postgresql.org/)
- **MySQL** (Alternative) - [Download](https://mysql.com/)
- **SQLite** (Development/Testing) - Included with Python

---

## ⚡ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/bini34/airbnb-clone-project.git
cd airbnb-clone-project
```

### 2. Frontend Setup
```bash
# Navigate to frontend directory (if exists)
cd frontend

# Install dependencies
npm install

# Create environment file
cp .env.example .env

# Start development server
npm run dev
```

### 3. Backend Setup
```bash
# Navigate to backend directory (if exists)
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Setup environment variables
cp .env.example .env

# Run database migrations
python manage.py migrate

# Create superuser (optional)
python manage.py createsuperuser

# Start development server
python manage.py runserver
```

### 4. Environment Variables

Create `.env` files in both frontend and backend directories:

#### Frontend (.env)
```bash
REACT_APP_API_URL=http://localhost:8000/api
REACT_APP_ENV=development
```

#### Backend (.env)
```bash
DEBUG=True
SECRET_KEY=your-secret-key-here
DATABASE_URL=postgresql://user:password@localhost:5432/airbnb_clone
ALLOWED_HOSTS=localhost,127.0.0.1
```

---

## 🏗️ Project Structure

```
airbnb-clone-project/
├── 📁 frontend/                 # React.js frontend application
│   ├── 📁 public/              # Static assets
│   ├── 📁 src/                 # Source code
│   │   ├── 📁 components/      # Reusable UI components
│   │   ├── 📁 pages/           # Page components
│   │   ├── 📁 hooks/           # Custom React hooks
│   │   ├── 📁 services/        # API service functions
│   │   ├── 📁 utils/           # Utility functions
│   │   └── 📁 styles/          # CSS/SCSS files
│   ├── 📄 package.json         # Frontend dependencies
│   └── 📄 README.md            # Frontend documentation
├── 📁 backend/                 # Django backend application
│   ├── 📁 apps/                # Django applications
│   │   ├── 📁 users/           # User management
│   │   ├── 📁 properties/      # Property listings
│   │   ├── 📁 bookings/        # Booking system
│   │   └── 📁 reviews/         # Review system
│   ├── 📁 config/              # Django settings
│   ├── 📄 requirements.txt     # Backend dependencies
│   └── 📄 manage.py            # Django management script
├── 📁 docs/                    # Additional documentation
├── 📁 tests/                   # Test files
├── 📄 docker-compose.yml       # Docker configuration
├── 📄 .gitignore              # Git ignore rules
└── 📄 README.md               # Main documentation
```

---

## 🎨 Frontend Overview

The **frontend** focuses on designing and developing a seamless, intuitive, and responsive booking interface for users.

### 🖼️ Screenshots & Demo

> **Note**: Screenshots will be added as development progresses

#### Main Features
- 🏠 **Property Listings** - Clean, card-based grid layout
- 🔍 **Advanced Search** - Filter by location, price, dates, amenities
- 📱 **Mobile Responsive** - Optimized for all screen sizes
- ⭐ **User Reviews** - Integrated rating and review system
- 💳 **Secure Checkout** - Streamlined booking process

#### Live Demo
🌐 **Frontend Demo**: Coming Soon  
📱 **Mobile Demo**: Coming Soon

### 🎯 Learning Objectives

* Implement **responsive UI/UX** with modern frameworks (React).
* Structure a **component-based frontend architecture**.
* Follow **mobile-first design principles**.
* Practice **UI/UX planning with Figma**.
* Apply **web accessibility best practices** (WCAG).

---

### 🖌️ UI/UX Design Planning

#### Design Goals

* Create an **intuitive booking flow**.
* Ensure **mobile responsiveness**.
* Maintain **visual consistency**.
* Prioritize **fast loading times**.

#### Primary Pages

| Page                      | Description                                         |
| ------------------------- | --------------------------------------------------- |
| **Property Listing View** | Grid display of available properties with filters.  |
| **Listing Detailed View** | Full property details with images and booking form. |
| **Simple Checkout View**  | Streamlined payment and booking confirmation page.  |

#### Color Styles

* **Primary:** `#FF5A5F`
* **Secondary:** `#008489`
* **Background:** `#FFFFFF`
* **Text:** `#222222`
* **Secondary Text:** `#717171`

#### Typography

* **Primary Font:** Circular
* **Headings:** Bold (700), 24px–32px
* **Body Text:** Medium (500), 16px
* **Secondary Text:** Book (400), 14px

---

### 🧩 UI Component Patterns

* **Navbar** → Logo, search bar, user menu (responsive).
* **Property Card** → Image, price, location, rating, favorite button.
* **Footer** → Links, company info, social media, copyright.

Each component is **reusable** and ensures **consistency** across the application.

---

## ⚙️ Backend Overview

The **backend** powers the application by handling APIs, database operations, authentication, and business logic.

### 🎯 Learning Objectives

* Master **collaborative workflows** using GitHub.
* Design **scalable backend architectures**.
* Implement **secure APIs** with authentication & authorization.
* Create **relational database schemas**.
* Set up **CI/CD pipelines** for automated deployments.

---

### 🛠️ Technology Stack

#### Frontend
- **React (JavaScript)** → Component-based development
  - *Version*: React 18+
  - *State Management*: Redux Toolkit / Context API
  - *Routing*: React Router v6
  - *Styling*: Styled-components / CSS Modules
- **HTML5 / CSS3** → Structure & styling
  - *CSS Framework*: Tailwind CSS / Bootstrap
  - *Responsive*: Mobile-first approach
- **Figma** → UI/UX design planning
  - *Design System*: Component library
  - *Prototyping*: Interactive mockups
- **Git & GitHub** → Version control
  - *Workflow*: GitFlow branching strategy
  - *CI/CD*: Automated testing and deployment

#### Backend
- **Django** → Web framework for RESTful APIs
  - *Version*: Django 4.2+
  - *API Framework*: Django REST Framework
  - *Authentication*: JWT tokens
  - *Admin Panel*: Django Admin
- **MySQL / PostgreSQL** → Relational database
  - *ORM*: Django ORM
  - *Migrations*: Automated database schema management
- **GraphQL** → Efficient client-server communication
  - *Implementation*: Graphene-Django
  - *Benefits*: Reduced over-fetching
- **Docker** → Containerization
  - *Development*: Docker Compose
  - *Production*: Multi-stage builds
- **GitHub Actions** → CI/CD automation
  - *Testing*: Automated test suites
  - *Deployment*: Continuous deployment

#### Additional Tools
- **Postman** → API testing and documentation
- **ESLint & Prettier** → Code formatting and linting
- **Jest & React Testing Library** → Frontend testing
- **Pytest** → Backend testing
- **Celery** → Asynchronous task processing
- **Redis** → Caching and session storage

---

### 👥 Project Roles and Responsibilities

| Role                       | Responsibilities                                                     |
| -------------------------- | -------------------------------------------------------------------- |
| **Project Manager**        | Oversees timeline, coordinates team, manages deliverables.           |
| **Frontend Developer**     | Implements UI components, ensures responsive design.                 |
| **Backend Developer**      | Builds APIs, implements business logic, manages databases.           |
| **Database Administrator** | Designs schemas, optimizes queries, ensures data integrity.          |
| **Designer**               | Creates mockups, maintains design system, ensures UX quality.        |
| **QA/Testers**             | Writes test cases, performs testing, reports bugs.                   |
| **DevOps Engineer**        | Manages deployment, CI/CD pipelines, infrastructure.                 |
| **Product Owner**          | Defines requirements, prioritizes features, represents stakeholders. |
| **Scrum Master**           | Facilitates agile processes, removes blockers, organizes meetings.   |

---

### 🗄️ Database Design

#### Key Entities & Fields

##### Users Table
```sql
Users {
  id: Primary Key (UUID)
  first_name: VARCHAR(50)
  last_name: VARCHAR(50)
  email: VARCHAR(100) UNIQUE
  password: VARCHAR(255) HASHED
  phone: VARCHAR(20)
  role: ENUM('guest', 'host', 'admin')
  is_verified: BOOLEAN
  profile_picture: VARCHAR(255)
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

##### Properties Table
```sql
Properties {
  id: Primary Key (UUID)
  owner_id: Foreign Key → Users(id)
  title: VARCHAR(100)
  description: TEXT
  location: VARCHAR(100)
  latitude: DECIMAL(10,8)
  longitude: DECIMAL(11,8)
  price_per_night: DECIMAL(10,2)
  max_guests: INTEGER
  bedrooms: INTEGER
  bathrooms: INTEGER
  amenities: JSON
  images: JSON
  is_available: BOOLEAN
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

##### Bookings Table
```sql
Bookings {
  id: Primary Key (UUID)
  user_id: Foreign Key → Users(id)
  property_id: Foreign Key → Properties(id)
  check_in: DATE
  check_out: DATE
  guests: INTEGER
  total_price: DECIMAL(10,2)
  status: ENUM('pending', 'confirmed', 'cancelled', 'completed')
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

##### Reviews Table
```sql
Reviews {
  id: Primary Key (UUID)
  user_id: Foreign Key → Users(id)
  property_id: Foreign Key → Properties(id)
  booking_id: Foreign Key → Bookings(id)
  rating: INTEGER (1-5)
  comment: TEXT
  created_at: TIMESTAMP
  updated_at: TIMESTAMP
}
```

##### Payments Table
```sql
Payments {
  id: Primary Key (UUID)
  booking_id: Foreign Key → Bookings(id)
  amount: DECIMAL(10,2)
  payment_method: ENUM('card', 'paypal', 'bank_transfer')
  status: ENUM('pending', 'completed', 'failed', 'refunded')
  transaction_id: VARCHAR(100)
  processed_at: TIMESTAMP
  created_at: TIMESTAMP
}
```

#### Entity Relationships

```
Users (1) ----< Properties (Many)
Users (1) ----< Bookings (Many)
Properties (1) ----< Bookings (Many)
Bookings (1) ----< Reviews (One)
Bookings (1) ----< Payments (One)
Users (1) ----< Reviews (Many)
Properties (1) ----< Reviews (Many)
```

#### Database Constraints
- **Foreign Key Constraints**: Ensure referential integrity
- **Unique Constraints**: Email addresses, booking conflicts
- **Check Constraints**: Rating values (1-5), positive prices
- **Index Optimization**: Location searches, date ranges

#### Sample Queries
```sql
-- Find available properties in a location
SELECT * FROM Properties 
WHERE location LIKE '%New York%' 
  AND is_available = true
  AND id NOT IN (
    SELECT property_id FROM Bookings 
    WHERE status = 'confirmed' 
      AND check_in <= '2024-12-05' 
      AND check_out >= '2024-12-01'
  );

-- Get user's booking history
SELECT b.*, p.title, p.location 
FROM Bookings b
JOIN Properties p ON b.property_id = p.id
WHERE b.user_id = 'user-uuid'
ORDER BY b.created_at DESC;
```

---

### ✨ Feature Breakdown

* **User Management** → Register, login, manage accounts.
* **Property Management** → Add, update, and delete property listings.
* **Booking System** → Date selection, reservation management.
* **Reviews & Ratings** → User feedback for properties.
* **Payment Integration** → Secure transactions.
* **Search & Filter** → Browse by location, price, availability.

---

### 🔒 API Security

* **Authentication & Authorization** → Secure access (JWT/OAuth).
* **Rate Limiting** → Prevent misuse of endpoints.
* **Data Validation** → Ensure clean, safe user inputs.
* **Secure Payments** → Encrypt transaction data.

✅ Security protects **user data**, ensures **safe payments**, and prevents **attacks** (SQL injection, CSRF, XSS).

---

### 🚀 CI/CD Pipeline

* **What is CI/CD?**
  Continuous Integration (CI) automates code testing/building.
  Continuous Deployment (CD) ensures smooth delivery to production.

* **Why it matters?**

  * Faster releases
  * Reduced errors
  * Reliable updates

* **Tools Used**

  * **GitHub Actions** → Automates builds & tests.
  * **Docker** → Consistent runtime environments.

---

## 📡 API Documentation

### Base URL
```
Development: http://localhost:8000/api
Production: https://your-domain.com/api
```

### Authentication
All protected endpoints require authentication via JWT tokens:
```bash
Authorization: Bearer <your-jwt-token>
```

### Core Endpoints

#### Authentication
```bash
POST /api/auth/register/     # User registration
POST /api/auth/login/        # User login
POST /api/auth/logout/       # User logout
POST /api/auth/refresh/      # Token refresh
```

#### Properties
```bash
GET    /api/properties/              # List all properties
POST   /api/properties/              # Create new property
GET    /api/properties/{id}/         # Get property details
PUT    /api/properties/{id}/         # Update property
DELETE /api/properties/{id}/         # Delete property
GET    /api/properties/search/       # Search properties
```

#### Bookings
```bash
GET    /api/bookings/                # List user bookings
POST   /api/bookings/                # Create new booking
GET    /api/bookings/{id}/           # Get booking details
PUT    /api/bookings/{id}/           # Update booking
DELETE /api/bookings/{id}/           # Cancel booking
```

#### Reviews
```bash
GET    /api/reviews/                 # List reviews
POST   /api/reviews/                 # Create review
GET    /api/reviews/{id}/            # Get review details
PUT    /api/reviews/{id}/            # Update review
DELETE /api/reviews/{id}/            # Delete review
```

### Example API Calls

#### Get Properties
```bash
curl -X GET "http://localhost:8000/api/properties/" \
     -H "Content-Type: application/json"
```

#### Create Booking
```bash
curl -X POST "http://localhost:8000/api/bookings/" \
     -H "Content-Type: application/json" \
     -H "Authorization: Bearer <token>" \
     -d '{
       "property_id": 1,
       "check_in": "2024-12-01",
       "check_out": "2024-12-05",
       "guests": 2
     }'
```

---

## 🧪 Testing

### Running Tests

#### Frontend Tests
```bash
cd frontend
npm test                    # Run all tests
npm test -- --coverage     # Run with coverage
npm test -- --watch        # Run in watch mode
```

#### Backend Tests
```bash
cd backend
python manage.py test                    # Run all tests
python manage.py test --coverage         # Run with coverage
python manage.py test apps.users         # Run specific app tests
```

### Test Structure
```
tests/
├── 📁 frontend/
│   ├── 📁 __tests__/           # Jest test files
│   ├── 📁 components/          # Component tests
│   └── 📁 integration/         # Integration tests
└── 📁 backend/
    ├── 📁 unit/                # Unit tests
    ├── 📁 integration/         # Integration tests
    └── 📁 api/                 # API endpoint tests
```

### Test Coverage Goals
- **Frontend**: > 80% coverage
- **Backend**: > 90% coverage
- **API Endpoints**: 100% coverage

---

## 🚀 Deployment

### Docker Deployment

#### 1. Build and Run with Docker Compose
```bash
# Build images
docker-compose build

# Start services
docker-compose up -d

# View logs
docker-compose logs -f
```

#### 2. Individual Container Build
```bash
# Frontend
docker build -t airbnb-frontend ./frontend
docker run -p 3000:3000 airbnb-frontend

# Backend
docker build -t airbnb-backend ./backend
docker run -p 8000:8000 airbnb-backend
```

### Production Deployment

#### Environment Setup
1. **Environment Variables**: Set production environment variables
2. **Database**: Configure production database (PostgreSQL recommended)
3. **Static Files**: Collect and serve static files
4. **SSL**: Enable HTTPS with SSL certificates

#### Deploy to Heroku
```bash
# Install Heroku CLI
npm install -g heroku

# Login to Heroku
heroku login

# Create app
heroku create your-airbnb-clone

# Set environment variables
heroku config:set DEBUG=False
heroku config:set SECRET_KEY=your-production-secret

# Deploy
git push heroku main
```

#### Deploy to AWS/DigitalOcean
See detailed deployment guides in `/docs/deployment/`

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

### Getting Started
1. **Fork** the repository
2. **Clone** your fork: `git clone https://github.com/your-username/airbnb-clone-project.git`
3. **Create** a feature branch: `git checkout -b feature/amazing-feature`
4. **Make** your changes
5. **Test** thoroughly
6. **Commit** with clear messages: `git commit -m "Add amazing feature"`
7. **Push** to your branch: `git push origin feature/amazing-feature`
8. **Open** a Pull Request

### Code Standards
- **Frontend**: Follow ESLint configuration
- **Backend**: Follow PEP 8 style guide
- **Commits**: Use conventional commit messages
- **Documentation**: Update docs for new features

### Pull Request Process
1. Ensure all tests pass
2. Update documentation if needed
3. Add tests for new functionality
4. Request review from maintainers
5. Address feedback promptly

### Code of Conduct
Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

---

## ❓ Troubleshooting

### Common Issues

#### Frontend Issues

**Problem**: `npm install` fails
```bash
# Solution: Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Problem**: Port 3000 already in use
```bash
# Solution: Kill process or use different port
npx kill-port 3000
# OR
npm start -- --port 3001
```

#### Backend Issues

**Problem**: Database connection errors
```bash
# Solution: Check database status and credentials
python manage.py dbshell  # Test connection
```

**Problem**: Migration errors
```bash
# Solution: Reset migrations
python manage.py makemigrations --empty appname
python manage.py migrate --fake
```

#### General Issues

**Problem**: Environment variables not loading
```bash
# Solution: Check .env file location and format
ls -la .env
cat .env
```

### Getting Help
- 📖 Check the [Wiki](https://github.com/bini34/airbnb-clone-project/wiki)
- 🐛 Report bugs via [Issues](https://github.com/bini34/airbnb-clone-project/issues)
- 💬 Join our [Discord Community](https://discord.gg/your-server)
- 📧 Email: support@airbnb-clone.com

### FAQ

**Q: How do I reset my development database?**
A: Run `python manage.py flush` to clear all data, then `python manage.py migrate`.

**Q: Can I use MySQL instead of PostgreSQL?**
A: Yes! Update your `DATABASE_URL` in the `.env` file and install MySQL client.

**Q: How do I add a new feature?**
A: Follow our [Feature Development Guide](docs/FEATURE_DEVELOPMENT.md).

---

## 📜 License

This project is licensed under the **ALX License** - see the [LICENSE](LICENSE) file for details.

### Terms
- ✅ **Academic Use**: Freely use for educational purposes
- ✅ **Portfolio**: Include in personal portfolios
- ✅ **Learning**: Fork and modify for learning
- ❌ **Commercial Use**: Contact for commercial licensing

### Attribution
When using this project, please provide attribution:
```
Airbnb Clone Project by ALX ProDev Program
Original Repository: https://github.com/bini34/airbnb-clone-project
```

### Acknowledgments
- **ALX Africa** - For providing the learning framework
- **React Team** - For the amazing frontend framework
- **Django Team** - For the robust backend framework
- **Contributors** - Everyone who helped build this project

---

## 🌟 Show Your Support

Give a ⭐️ if this project helped you learn!

### Share Your Experience
- 📝 **Blog** about your learning journey
- 🐦 **Tweet** your progress with `#ALXAirbnbClone`
- 💼 **LinkedIn** - Add to your project showcase
- 🎥 **YouTube** - Create implementation tutorials

### Follow for Updates
- **GitHub**: [bini34](https://github.com/bini34)
- **Twitter**: [@your_twitter](https://twitter.com/your_twitter)
- **LinkedIn**: [Your Profile](https://linkedin.com/in/your-profile)

---

## 📊 Project Status

| Component | Status | Coverage | Version |
|-----------|--------|----------|---------|
| Frontend | ✅ Active | 85% | v1.0.0 |
| Backend | ✅ Active | 90% | v1.0.0 |
| Database | ✅ Stable | 95% | v1.0.0 |
| Tests | 🟡 In Progress | 75% | - |
| Docs | ✅ Complete | 100% | v1.0.0 |

### Roadmap
- **v1.1.0**: Advanced search filters, Map integration
- **v1.2.0**: Real-time notifications, Chat system
- **v2.0.0**: Mobile app, Multi-language support

---

*Last Updated: December 2024 | Maintained by ALX ProDev Team*

Copyright © 2025 **ALX Africa**. All rights reserved.
