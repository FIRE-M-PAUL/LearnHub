# LearnHub - Student Course Management System

A comprehensive Flask-based web application for managing student information, courses, and academic records. Built with modern web technologies and designed for educational institutions.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Database Schema](#database-schema)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [File Structure](#file-structure)
- [Development](#development)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

LearnHub is a full-featured Student Course Management System that allows educational institutions to efficiently manage student data, course information, and academic records. The system provides a user-friendly web interface for administrators, teachers, and students to interact with the platform.

### Key Highlights

- **Modern Web Stack**: Built with Flask, SQLite, HTML5, CSS3, and JavaScript
- **Responsive Design**: Mobile-friendly interface using Bootstrap 5
- **Real-time Search**: Advanced search functionality with live results
- **Session Management**: Recent student activity tracking
- **Data Export**: CSV export capabilities for reports
- **RESTful APIs**: Comprehensive API endpoints for all operations

## ✨ Features

### Core Functionalities

#### 🏠 Dashboard

- **Overview Statistics**: Total students, active courses, graduation rates
- **Recent Activity**: Track recently added/edited students
- **Quick Actions**: Direct links to view, edit, and delete students
- **Real-time Updates**: Session-based recent student tracking

#### 👨‍🎓 Student Management

- **Add Students**: Create new student profiles with personal details
- **View Students**: Browse all students with course information
- **Edit Students**: Update student information and course enrollments
- **Delete Students**: Remove students from the system
- **Student Profiles**: Detailed individual student pages

#### 📚 Course Management

- **Course Enrollment**: Assign multiple courses to students
- **Course Tracking**: Monitor student-course relationships
- **Course Analytics**: Average courses per student statistics

#### 🔍 Advanced Search

- **Multi-field Search**: Search by name, student ID, email, or course
- **Live Search**: Real-time search results as you type
- **Advanced Filters**: Age range, course filters, sorting options
- **Search History**: Track and manage search queries
- **Bulk Operations**: Select and perform actions on multiple students
- **Export Results**: Download search results as CSV files

#### 📊 Analytics & Reporting

- **Student Statistics**: Total count, new students, graduation rates
- **Course Analytics**: Active courses, enrollment statistics
- **Export Capabilities**: Generate reports in CSV format

### Technical Features

#### 🔐 Security

- **Input Validation**: Email format validation, duplicate checking
- **Data Integrity**: Foreign key constraints, unique constraints
- **Session Security**: Secure session management with expiration

#### 🎨 User Interface

- **Responsive Design**: Works on desktop, tablet, and mobile
- **Modern UI**: Clean, intuitive interface with Font Awesome icons
- **Interactive Elements**: Notifications, confirmations, live updates
- **Accessibility**: Semantic HTML and proper ARIA labels

#### ⚡ Performance

- **Optimized Queries**: Efficient database queries with joins
- **Session Storage**: Fast access to recent student data
- **Caching**: Static file caching for better performance

## 🏗️ System Architecture

```
LearnHub System Architecture
├── Frontend (HTML/CSS/JS)
│   ├── Landing Page (index.html)
│   ├── Dashboard (Dashboard.html)
│   ├── Student Management
│   │   ├── Add Student (add.html)
│   │   ├── View Students (view.html)
│   │   ├── Edit Student (edits.html)
│   │   └── Student Profile (view_student.html)
│   ├── Search Interface (search.html)
│   └── Static Assets (CSS, Images, JS)
│
├── Backend (Flask Application)
│   ├── Main Application (manage.py)
│   ├── Database Layer (SQLite)
│   ├── Session Management
│   └── API Endpoints
│
└── Database (SQLite)
    ├── Users Table
    ├── Students Table
    ├── Courses Table
    └── Student_Courses Junction Table
```

### Technology Stack

- **Backend**: Python 3.x, Flask 2.x
- **Database**: SQLite 3.x
- **Frontend**: HTML5, CSS3, JavaScript ES6+
- **UI Framework**: Bootstrap 5.1.3
- **Icons**: Font Awesome 6.0.0
- **Development**: Modern web standards

## 🗄️ Database Schema

### Tables Overview

#### 1. Users Table

````sql

#### 2. Students Table

```sql
CREATE TABLE students (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    student_id TEXT NOT NULL UNIQUE,
    name TEXT NOT NULL,
    age INTEGER NOT NULL,
    email TEXT NOT NULL UNIQUE,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
````

#### 3. Courses Table

```sql
CREATE TABLE courses (
    course_id INTEGER PRIMARY KEY AUTOINCREMENT,
    course_name TEXT NOT NULL UNIQUE
);
```

#### 4. Student_Courses Junction Table

```sql
CREATE TABLE student_courses (
    student_id INTEGER NOT NULL,
    course_id INTEGER NOT NULL,
    PRIMARY KEY (student_id, course_id),
    FOREIGN KEY (student_id) REFERENCES students(id) ON DELETE CASCADE,
    FOREIGN KEY (course_id) REFERENCES courses(course_id) ON DELETE CASCADE
);
```

### Relationships

- **One-to-Many**: Students ↔ Student_Courses
- **One-to-Many**: Courses ↔ Student_Courses
- **Many-to-Many**: Students ↔ Courses (through junction table)

## 🚀 Installation & Setup

### System Requirements

#### Minimum Requirements

- **Operating System**: Windows 10/11, macOS 10.15+, or Linux (Ubuntu 18.04+)
- **Python Version**: Python 3.7 or higher (3.9+ recommended)
- **Memory**: 512MB RAM minimum, 1GB recommended
- **Storage**: 100MB free space
- **Network**: Internet connection for initial setup

#### Required Software

- **Python 3.x**: Download from [python.org](https://python.org)
- **Git**: For cloning the repository (optional if downloading ZIP)
- **Text Editor/IDE**: VS Code, PyCharm, or any code editor
- **Web Browser**: Chrome, Firefox, Safari, or Edge (modern versions)

### Installation Methods

#### Method 1: Clone from Git Repository (Recommended)

1. **Install Git** (if not already installed)

   ```bash
   # On Ubuntu/Debian
   sudo apt-get install git

   # On macOS
   brew install git

   # On Windows
   # Download from https://git-scm.com/download/win
   ```

2. **Clone the Repository**

   ```bash
   git clone <repository-url>
   cd TechXo
   ```

3. **Verify Repository Contents**
   ```bash
   ls -la
   ```
   You should see: `manage.py`, `frontend/`, `README.md`, `requirements.txt`, etc.

#### Method 2: Download ZIP File

1. **Download** the project ZIP from the repository
2. **Extract** to your desired location
3. **Navigate** to the project directory:
   ```bash
   cd TechXo
   ```

### Environment Setup

#### Option A: Virtual Environment (Recommended)

**Why use a virtual environment?**

- Isolates project dependencies
- Prevents conflicts with system Python packages
- Allows different projects to use different package versions

**Windows Setup:**

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Verify activation (should show venv path)
where python
```

**macOS/Linux Setup:**

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Verify activation (should show venv path)
which python
```

#### Option B: System-wide Installation (Not Recommended)

```bash
# Install Flask globally (not recommended for production)
pip install flask
```

### Dependency Installation

#### Automatic Installation (Recommended)

1. **Activate Virtual Environment** (if using one)
2. **Install from requirements.txt**

   ```bash
   pip install -r requirements.txt
   ```

3. **Verify Installation**
   ```bash
   python -c "import flask; print('Flask version:', flask.__version__)"
   ```

#### Manual Installation

If you prefer to install packages manually:

```bash
# Install Flask
pip install flask==2.3.3

# Install Gunicorn (for production deployment)
pip install gunicorn==21.2.0

# Verify installations
pip list | grep -E "(flask|gunicorn)"
```

### Database Setup

#### Automatic Database Creation

The application automatically creates the SQLite database on first run:

1. **Start the Application**

   ```bash
   python manage.py
   ```

2. **Check Database Creation**
   ```bash
   ls -la *.db
   ```
   You should see: `studentms.db` and `test_studentms.db`

#### Manual Database Setup

If you need to create the database manually:

```bash
# Run the application once to create tables
python manage.py

# Or run the test script to populate with sample data
python test_database.py
```

#### Database Verification

Check if tables were created successfully:

```bash
# Connect to database and list tables
python -c "
import sqlite3
conn = sqlite3.connect('studentms.db')
cursor = conn.cursor()
cursor.execute(\"SELECT name FROM sqlite_master WHERE type='table';\")
tables = cursor.fetchall()
print('Created tables:', [table[0] for table in tables])
conn.close()
"
```

### Application Configuration

#### Basic Configuration

1. **Check Application Structure**

   ```bash
   # Verify main files exist
   ls -la manage.py frontend/ studentms.db
   ```

2. **Review Configuration** (in manage.py)
   - Database path: `studentms.db`
   - Session timeout: 24 hours
   - Debug mode: Enabled for development

#### Environment Variables (Optional)

Create a `.env` file for custom configuration:

```bash
# Create environment file
touch .env

# Add custom settings (optional)
echo "FLASK_ENV=development" >> .env
echo "SECRET_KEY=your-custom-secret-key" >> .env
```

### Running the Application

#### Development Mode

1. **Activate Virtual Environment** (if using)
2. **Start Development Server**

   ```bash
   python manage.py
   ```

3. **Access Application**

   - Open browser: `http://localhost:5000`
   - You should see the LearnHub landing page

4. **Verify Functionality**
   - Click "GET STARTED" to access dashboard
   - Try adding a test student
   - Test search functionality

#### Production Mode

1. **Install Production Server**

   ```bash
   pip install gunicorn
   ```

2. **Run with Gunicorn**

   ```bash
   gunicorn -w 4 -b 0.0.0.0:8000 manage:app
   ```

3. **Access Production Server**
   - Open browser: `http://localhost:8000`
   - Or your server's IP address

### Troubleshooting

#### Common Issues

**1. Port Already in Use**

```bash
# Find process using port 5000
netstat -tulpn | grep :5000

# Kill the process (Linux/macOS)
kill -9 <PID>

# Or use different port
python manage.py --port 5001
```

**2. Database Connection Issues**

```bash
# Check database file permissions
ls -la studentms.db

# Recreate database if corrupted
rm studentms.db
python manage.py
```

**3. Import Errors**

```bash
# Reinstall dependencies
pip uninstall flask
pip install flask==2.3.3

# Clear pip cache
pip cache purge
```

**4. Virtual Environment Issues**

```bash
# Recreate virtual environment
rm -rf venv
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

#### Debug Mode

Enable verbose error messages:

```python
# In manage.py, set debug=True
app.run(debug=True, host='0.0.0.0', port=5000)
```

### Testing the Setup

#### Quick Functionality Test

1. **Start Application**

   ```bash
   python manage.py
   ```

2. **Test Basic Pages**

   - Landing page: `http://localhost:5000`
   - Dashboard: `http://localhost:5000/dashboard`
   - Add Student: `http://localhost:5000/add`

3. **Test Database Operations**

   ```bash
   python test_database.py
   ```

4. **Test API Endpoints**

   ```bash
   # Test search API
   curl "http://localhost:5000/api/search?q=test"

   # Test dashboard API
   curl "http://localhost:5000/api/recent_students"
   ```

#### System Health Check

```bash
# Check Python version
python --version

# Check Flask installation
python -c "import flask; print('Flask OK')"

# Check database
python -c "
import sqlite3
conn = sqlite3.connect('studentms.db')
cursor = conn.cursor()
cursor.execute('SELECT COUNT(*) FROM students')
count = cursor.fetchone()[0]
print(f'Database OK - {count} students')
conn.close()
"
```

### Post-Setup Optimization

#### Performance Tuning

1. **Enable Production Settings**

   ```python
   # In manage.py
   app.config['DEBUG'] = False
   app.config['TESTING'] = False
   ```

2. **Database Optimization**

   ```sql
   -- Run these commands in SQLite browser if needed
   PRAGMA journal_mode = WAL;
   PRAGMA synchronous = NORMAL;
   ```

3. **Static File Caching**
   - Configure web server for static file caching
   - Use CDN for external resources (Bootstrap, Font Awesome)

#### Security Considerations

1. **Change Default Secret Key**

   ```python
   # Generate secure secret key
   import secrets
   secret_key = secrets.token_hex(32)
   ```

2. **Database Security**

   - Set appropriate file permissions
   - Regular backups
   - Input validation

3. **HTTPS Setup** (for production)
   - Use reverse proxy (nginx, Apache)
   - Enable SSL/TLS certificates

### Getting Help

If you encounter issues:

1. **Check Error Messages** in the console/terminal
2. **Review Logs** in your browser's developer tools
3. **Test Database** with the provided test script
4. **Verify Dependencies** with `pip list`

### Next Steps

After successful setup:

1. **Explore the Dashboard** - View system statistics
2. **Add Sample Data** - Use the test database script
3. **Customize Settings** - Modify configuration as needed
4. **Deploy to Production** - Follow deployment guidelines below

**🎉 Congratulations!** Your LearnHub Student Course Management System is now ready to use!

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
FLASK_APP=manage.py
FLASK_ENV=development
SECRET_KEY=your-secret-key-here
DATABASE_URL=sqlite:///studentms.db
```

### Database Configuration

The application uses SQLite by default. To use a different database:

1. Install the appropriate database driver
2. Update the `DATABASE` variable in `manage.py`
3. Modify the connection string accordingly

### Session Configuration

Session settings in `manage.py`:

- `app.secret_key`: Set to a secure random string
- `app.permanent_session_lifetime`: Set session duration (default: 24 hours)

## 📖 Usage

### Getting Started

1. **Access the Landing Page**

   - Navigate to `http://localhost:5000`
   - Click "GET STARTED" to access the dashboard

2. **Dashboard Overview**

   - View total students, active courses, and statistics
   - See recently added/edited students
   - Access quick action buttons

3. **Adding Students**

   - Navigate to "Add" from the navigation menu
   - Fill in student details (ID, name, age, email, courses)
   - Submit the form to add the student

4. **Managing Students**

   - **View**: Browse all students with their course information
   - **Edit**: Click "Edit" to modify student details
   - **Delete**: Click "Delete" to remove students (with confirmation)

5. **Search Functionality**
   - Use the search page to find students
   - Search by name, student ID, email, or course
   - Use advanced filters for precise results
   - Export results to CSV

### User Roles

The system supports three user roles:

- **Administrator**: Full access to all features
- **Teacher**: Can view and manage students
- **Student**: Limited access (view own profile)

## 🔌 API Endpoints

### Student Management APIs

| Endpoint             | Method   | Description          |
| -------------------- | -------- | -------------------- |
| `/add`               | POST     | Add new student      |
| `/view`              | GET      | Get all students     |
| `/view_student/<id>` | GET      | Get specific student |
| `/edit_student/<id>` | GET/POST | Edit student         |
| `/delete/<id>`       | GET      | Delete student       |

### Search APIs

| Endpoint                   | Method          | Description                  |
| -------------------------- | --------------- | ---------------------------- |
| `/search`                  | GET/POST        | Search students              |
| `/api/search`              | GET             | Live search API              |
| `/api/search/advanced`     | GET             | Advanced search with filters |
| `/api/search/history`      | GET/POST/DELETE | Search history management    |
| `/api/search/export`       | GET             | Export search results        |
| `/api/search/bulk-actions` | POST            | Bulk operations              |

### Dashboard APIs

| Endpoint               | Method | Description          |
| ---------------------- | ------ | -------------------- |
| `/dashboard`           | GET    | Dashboard data       |
| `/api/recent_students` | GET    | Recent students data |
| `/api/check_duplicate` | GET    | Check for duplicates |

### Utility APIs

| Endpoint     | Method | Description     |
| ------------ | ------ | --------------- |
| `/`          | GET    | Landing page    |
| Static files | GET    | CSS, JS, images |

## 📁 File Structure

```
TechXo/
├── manage.py                    # Main Flask application
├── studentms.db                 # Main database file
├── test_studentms.db           # Test database file
├── test_database.py            # Database testing script
├── README.md                   # This file
├── TODO.md                     # Development tasks
├── TODO_mobile.md              # Mobile development tasks
├── TODO_search_enhancements.md # Search feature development
└── frontend/
    ├── Pages/
    │   ├── index.html          # Landing page
    │   ├── Dashboard.html      # Main dashboard
    │   ├── add.html            # Add student form
    │   ├── view.html           # View all students
    │   ├── edits.html          # Edit student form
    │   ├── view_student.html   # Individual student profile
    │   ├── search.html         # Search interface
    │   └── scripts.js          # JavaScript functionality
    └── static/
        ├── index.css           # Landing page styles
        ├── styles.css          # Main application styles
        └── images/
            ├── LearnHub.png    # Logo image
            └── LH.png          # Secondary logo
```

## 🛠️ Development

### Code Structure

#### Backend (manage.py)

- **Route Handlers**: Flask routes for all pages and API endpoints
- **Database Operations**: SQLite connection and query functions
- **Session Management**: Recent students tracking
- **Validation**: Input validation and duplicate checking

#### Frontend Structure

- **HTML Templates**: Jinja2 templated HTML files
- **CSS Styling**: Bootstrap-based responsive design
- **JavaScript**: Interactive functionality and API calls

### Adding New Features

1. **Backend Changes**

   - Add new routes in `manage.py`
   - Create database tables if needed
   - Implement API endpoints

2. **Frontend Changes**

   - Create new HTML templates
   - Add corresponding CSS styles
   - Implement JavaScript functionality

3. **Database Changes**
   - Update schema if new tables are needed
   - Run database migrations
   - Update test data

### Code Style

- **Python**: PEP 8 style guide
- **HTML**: Semantic HTML5
- **CSS**: BEM methodology
- **JavaScript**: ES6+ standards

## 🧪 Testing

### Database Testing

Run the comprehensive database test:

```bash
python test_database.py
```

This test covers:

- Database connectivity
- Table creation and relationships
- Data insertion and integrity
- Search functionality
- Foreign key constraints
- Complex queries

### Manual Testing Checklist

- [ ] Landing page loads correctly
- [ ] Dashboard displays statistics
- [ ] Add student functionality works
- [ ] View students displays data correctly
- [ ] Edit student updates information
- [ ] Delete student removes data
- [ ] Search functionality returns results
- [ ] Session management works
- [ ] Export functionality generates CSV
- [ ] Responsive design works on mobile

## 🚀 Deployment

### Local Development

1. **Development Server**

   ```bash
   python manage.py
   ```

2. **Production Server** (using Gunicorn)
   ```bash
   pip install gunicorn
   gunicorn -w 4 -b 0.0.0.0:8000 manage:app
   ```

### Docker Deployment

Create a `Dockerfile`:

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
EXPOSE 5000
CMD ["python", "manage.py"]
```

### Cloud Deployment

The application can be deployed to:

- **Heroku**: Using the Heroku Python buildpack
- **AWS**: Using Elastic Beanstalk or EC2
- **Google Cloud**: Using App Engine or Cloud Run
- **Azure**: Using App Service

## 🤝 Contributing

### Development Workflow

1. **Fork the Repository**
2. **Create Feature Branch**: `git checkout -b feature/new-feature`
3. **Make Changes**: Implement your feature
4. **Test Thoroughly**: Run tests and manual testing
5. **Commit Changes**: `git commit -am 'Add new feature'`
6. **Push Branch**: `git push origin feature/new-feature`
7. **Create Pull Request**

### Contribution Guidelines

- Follow PEP 8 for Python code
- Use semantic HTML and CSS
- Write clear, concise commit messages
- Add tests for new functionality
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For support and questions:

- Create an issue in the repository
- Contact the development team
- Check the documentation

## 🔄 Updates and Maintenance

### Regular Maintenance Tasks

- [ ] Database backup
- [ ] Security updates
- [ ] Dependency updates
- [ ] Performance monitoring
- [ ] User feedback collection

### Future Enhancements

- [ ] User authentication system
- [ ] Advanced reporting dashboard
- [ ] Mobile app development
- [ ] API rate limiting
- [ ] Multi-language support
- [ ] Advanced analytics
- [ ] Integration with external systems

---

**LearnHub** - Empowering Education Through Technology

_Built with ❤️ by Paul Mulilo and the LearnHub Team_
