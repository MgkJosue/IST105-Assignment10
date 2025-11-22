# Geo Weather Adventure 🌍

A Django web application that explores weather conditions in capital cities from randomly selected countries across different continents. This project integrates REST APIs, MongoDB storage, and dynamic data visualization.

## Features

- Select a continent to explore
- View weather data for 5 random capital cities
- Display temperature, humidity, and weather conditions
- Store search history in MongoDB
- View past searches with timestamps

## Technologies Used

- **Django 5.2** - Web framework
- **MongoDB** - Database for storing search history
- **REST Countries API** - Country and capital information
- **OpenWeatherMap API** - Real-time weather data
- **Python 3.x** - Programming language

## Prerequisites

Before you begin, ensure you have the following installed:

- Python 3.8 or higher
- MongoDB (Community Edition)
- pip (Python package manager)
- Git

## Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/IST105-Assignment10.git
cd IST105-Assignment10
```

### 2. Create Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install django requests pymongo python-dotenv
```

### 4. Get OpenWeatherMap API Key

1. Go to https://home.openweathermap.org/users/sign_up
2. Create a free account
3. Verify your email
4. Navigate to "API keys" section
5. Copy your API key
6. **Note:** API key activation may take 10-30 minutes

### 5. Configure API Key

Open `assignment10/settings.py` and find this line near the bottom:
```python
OPENWEATHERMAP_API_KEY = os.getenv('OPENWEATHERMAP_API_KEY')
```

Replace it with:
```python
OPENWEATHERMAP_API_KEY = 'your_api_key_here'
```

**Important:** Never commit your API key to GitHub. Add `settings.py` to `.gitignore` before pushing.

### 6. Start MongoDB

**Windows:**
```bash
# If installed as a service, it should already be running
# Otherwise, open a new terminal and run:
mongod
```

**macOS:**
```bash
brew services start mongodb-community
```

**Linux:**
```bash
sudo systemctl start mongodb
sudo systemctl status mongodb
```

Keep this terminal window open while running the application.

### 7. Run Database Migrations
```bash
python manage.py migrate
```

### 8. Start the Development Server
```bash
python manage.py runserver
```

You should see:
```
Starting development server at http://127.0.0.1:8000/
```

## Usage

1. Open your browser and navigate to: `http://127.0.0.1:8000/`
2. Select a continent from the dropdown menu
3. Click "Explore Weather"
4. View weather data for 5 random capital cities
5. Click "View Search History" to see past searches

## Application Structure
```
assignment10/
├── assignment10/           # Project settings
│   ├── settings.py        # Configuration
│   ├── urls.py           # URL routing
│   └── wsgi.py           # WSGI config
├── geoapp/               # Main application
│   ├── forms.py         # Continent selection form
│   ├── views.py         # Business logic
│   ├── templates/       # HTML templates
│   │   ├── continent_form.html
│   │   ├── search_results.html
│   │   └── history.html
├── manage.py            # Django CLI
├── .env                 # Environment variables (not in repo)
└── README.md           # This file
```

## API Endpoints

### REST Countries API
- **URL:** `https://restcountries.com/v3.1/region/{continent}`
- **Purpose:** Retrieve country information including capitals
- **Authentication:** None required

### OpenWeatherMap API
- **URL:** `https://api.openweathermap.org/data/2.5/weather`
- **Purpose:** Fetch current weather data
- **Authentication:** API key required

## MongoDB Collections

### weather_searches
Stores search history with the following structure:
```json
{
  "_id": ObjectId("..."),
  "continent": "Europe",
  "timestamp": ISODate("2024-11-22T..."),
  "results": [
    {
      "country": "Germany",
      "capital": "Berlin",
      "population": "83,240,525",
      "temperature": "8.5°C",
      "description": "Clear sky",
      "humidity": "75%"
    }
  ]
}
```

## Troubleshooting

### API Key Issues

**Problem:** Weather data shows "N/A"

**Solutions:**
- Verify API key is correctly set in `settings.py`
- Wait 10-30 minutes for API key activation
- Test the API key manually:
```
  https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_KEY&units=metric
```

### MongoDB Connection Issues

**Problem:** Cannot connect to MongoDB

**Solutions:**
- Ensure MongoDB is running: `mongod`
- Check MongoDB status: `sudo systemctl status mongodb` (Linux)
- Verify MongoDB is listening on port 27017

### Template Not Found

**Problem:** Blank pages or template errors

**Solutions:**
- Verify templates are in `geoapp/templates/`
- Ensure `'geoapp'` is in `INSTALLED_APPS` in `settings.py`
- Check `'APP_DIRS': True` in `TEMPLATES` configuration

### Import Errors

**Problem:** Module not found errors

**Solution:**
```bash
pip install django requests pymongo python-dotenv
```

## Testing MongoDB

To view stored searches:
```bash
# Connect to MongoDB shell
mongosh

# Or for older versions
mongo
```

Inside MongoDB shell:
```javascript
use geoweather
db.weather_searches.find().pretty()
exit
```

## Development Workflow

1. Make changes to code
2. Save files
3. Django auto-reloads (no need to restart server)
4. Refresh browser to see changes

To stop the server: Press `Ctrl + C`

## Git Workflow
```bash
# Initialize repository
git init
git remote add origin https://github.com/yourusername/IST105-Assignment10.git

# Create branches
git checkout -b main
git add .
git commit -m "Initial commit"
git push origin main

git checkout -b development
git push origin development

git checkout -b feature1
# Make changes
git add .
git commit -m "Add feature"
git push origin feature1
```

## Security Notes

⚠️ **Never commit sensitive information to GitHub:**

- API keys
- Database passwords
- Secret keys

Create a `.gitignore` file:
```
.env
*.pyc
__pycache__/
db.sqlite3
venv/
*.log
```

## License

This project is for educational purposes as part of IST105 - Introduction to Programming course.

## Author

Josue - Cybersecurity Student

## Acknowledgments

- REST Countries API: https://restcountries.com/
- OpenWeatherMap API: https://openweathermap.org/
- Django Documentation: https://docs.djangoproject.com/