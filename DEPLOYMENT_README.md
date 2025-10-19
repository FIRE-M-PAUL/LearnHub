# LearnHub Flask Application - PythonAnywhere Deployment Guide

## 🚀 Quick Deployment Steps

### Prerequisites
- PythonAnywhere account (free tier works)
- Your project files uploaded

### Step 1: Upload Files to PythonAnywhere
1. Create directory: `mkdir learnhub-project`
2. Upload these files to `learnhub-project/`:
   - `manage.py`
   - `requirements.txt`
   - `runtime.txt`
   - `Procfile`
   - `frontend/` folder (entire folder)

### Step 2: Setup Environment
```bash
cd learnhub-project
python3.9 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### Step 3: Configure Web App
1. Web tab → Add new web app → Flask → Python 3.9
2. Source code: `/home/yourusername/learnhub-project`
3. Application file: `manage.py`
4. Virtualenv: `/home/yourusername/learnhub-project/venv`

### Step 4: Environment Variables
Add in Web tab → Environment variables:
```
SECRET_KEY=your-secure-random-key-here
DATABASE_URL=/home/yourusername/learnhub-project/learnhub.db
```

### Step 5: Initialize Database
```bash
cd learnhub-project
source venv/bin/activate
python manage.py  # Run briefly to create DB, then Ctrl+C
```

### Step 6: Deploy
1. Web tab → Reload
2. Your app will be live at: `https://yourusername.pythonanywhere.com`

## 📋 File Checklist
- ✅ manage.py (Flask application)
- ✅ requirements.txt (dependencies)
- ✅ runtime.txt (Python version)
- ✅ Procfile (process definition)
- ✅ frontend/Pages/ (HTML templates)
- ✅ frontend/static/ (CSS, JS, images)

## 🔧 Troubleshooting
- **Import errors**: Check virtualenv activation and pip installs
- **Static files**: Verify frontend/static/ folder uploaded
- **Database**: Check DATABASE_URL environment variable
- **Templates**: Ensure frontend/Pages/ folder exists

## 🌐 Live URLs to Test
- Homepage: `https://yourusername.pythonanywhere.com/`
- Dashboard: `https://yourusername.pythonanywhere.com/dashboard`
- Add Student: `https://yourusername.pythonanywhere.com/add`
- View Students: `https://yourusername.pythonanywhere.com/view`
- Search: `https://yourusername.pythonanywhere.com/search`

## 📞 Support
If you encounter issues:
1. Check PythonAnywhere error logs in Web tab
2. Verify all files uploaded correctly
3. Ensure virtualenv is properly configured
4. Test locally first with `python manage.py`

Your LearnHub application is now ready for production deployment!
