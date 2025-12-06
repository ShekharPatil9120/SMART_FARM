# Django Smart Farming System - Implementation Summary

## Overview
Complete implementation of a comprehensive Django Smart Farming System with email notifications, real-time sensor data, cross-app data integration, automatic disease detection, and IoT sensor endpoints.

## Changes Made

### 1. **New Sensor Data API Endpoint** (`/sensor-data/`)
**File**: `accounts/views.py`
**File**: `accounts/urls.py`

**Endpoint Details**:
- **URL**: `/sensor-data/` (POST only)
- **Purpose**: Accept sensor data from IoT devices (temperature, humidity, moisture, air_quality)
- **Response**: JSON with status and message
- **Features**:
  - CSRF exempt for IoT devices
  - Stores data in Django cache for 1 hour
  - Validates JSON format
  - Returns appropriate HTTP status codes (200 for success, 400 for errors)

**Usage Examples**:
```bash
# Windows CMD
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"

# PowerShell
$body = @{temperature=28.5;humidity=65.2;moisture=45.0;air_quality=150} | ConvertTo-Json
Invoke-WebRequest -Uri "http://localhost:8000/sensor-data/" `
  -Method POST -ContentType "application/json" -Body $body
```

### 2. **Email Notification System**
**File**: `utils/email_utils.py`

**Function**: `send_action_notification(user, subject, message)`
- Sends email notifications for sensor updates, disease detection, crop recommendations
- Includes error handling with fail-safe mechanism
- Returns boolean indicating success/failure

**Usage**:
```python
from utils.email_utils import send_action_notification

send_action_notification(
    user,
    "Sensor Data Updated",
    f"New sensor readings: {sensor_data}"
)
```

### 3. **Sensor Notification Throttling**
**File**: `utils/sensor_utils.py`

**Function**: `should_send_sensor_email(user, new_data, cooldown_seconds=300)`
- Prevents email spam by throttling notifications
- Default cooldown: 5 minutes (300 seconds)
- Uses Django cache with time-based logic
- Tracks both last sensor data and timestamp

**Usage**:
```python
from utils.sensor_utils import should_send_sensor_email

if should_send_sensor_email(request.user, sensor_data):
    send_action_notification(
        request.user,
        "Sensor Data Updated",
        f"New sensor readings: {sensor_data}"
    )
```

### 4. **Crop Recommendation Persistence**
**File**: `crop_api/models.py`

**Model**: `Recommendation`
- Stores user's crop recommendations for homepage display
- Fields:
  - `user`: Foreign key to User
  - `recommended_crop`: CharField for crop name
  - `possible_cultivation`: TextField for cultivation details
  - `suggestions`: TextField for farming suggestions
  - `created_at`: Auto-timestamped creation date

**Database**:
```bash
python manage.py makemigrations crop_api
python manage.py migrate crop_api
```

### 5. **Crop Recommendation API & Form**
**File**: `crop_api/views.py`
**File**: `crop_api/templates/crop_api/index.html`

**Features**:
- POST form endpoint for crop recommendations
- REST API endpoint at `/crop-recommendation/`
- Hardcoded default NPK values: N=90, P=42, K=43
- Live sensor data fetch button via `https://shekharpatil202.pythonanywhere.com/get-latest/`
- Auto-fill form fields from external API
- Saves recommendations to database for authenticated users
- Sends email notifications on successful recommendation

**Form Inputs**:
```html
<input type="text" id="id_temperature" name="temperature" placeholder="°C">
<input type="text" id="id_humidity" name="humidity" placeholder="%">
<input type="text" id="id_air_quality" name="air_quality" placeholder="AQI">
<input type="number" id="id_nitrogen" name="nitrogen" placeholder="mg/kg">
<input type="number" id="id_phosphorus" name="phosphorus" placeholder="mg/kg">
<input type="number" id="id_potassium" name="potassium" placeholder="mg/kg">
```

### 6. **Automatic Disease Detection**
**File**: `detection/utils.py`
**File**: `detection/management/commands/check_images.py`

**Workflow**:
1. Scrapes latest image from remote camera: `https://shekharpatil2004.pythonanywhere.com/photos/`
2. Runs TensorFlow Lite model on image
3. Updates cache key `latest_detection` with {label, image_url}
4. Sends email notification if disease detected (not "Healthy")

**Management Command**:
```bash
python manage.py check_images
```

### 7. **Home Page Real-Time Data Display**
**File**: `accounts/views.py`
**File**: `accounts/templates/accounts/home.html`

**AJAX Endpoint** (`/home/?ajax=1`):
- Fetches sensor data from external API
- Retrieves latest crop recommendation
- Gets latest disease detection from cache
- Displays camera image from ESP32-CAM
- Shows motor state (ON/OFF)
- Sends throttled email notifications on sensor changes

**JSON Response**:
```json
{
    "temperature": 28.5,
    "humidity": 65.2,
    "moisture": 45.0,
    "air_quality": 150,
    "recommended_crop": "Wheat",
    "detected_disease": "Blight",
    "camera_image_url": "https://...",
    "motor_state": "ON"
}
```

## Files Structure

```
user_dashboard/
├── accounts/
│   ├── views.py          # sensor_data_endpoint + home_view
│   ├── urls.py           # /sensor-data/ route
│   └── templates/
│       └── accounts/
│           └── home.html # Real-time display with AJAX
├── crop_api/
│   ├── models.py         # Recommendation model
│   ├── views.py          # Crop recommendation logic
│   └── templates/
│       └── crop_api/
│           └── index.html # Form with live data fetch
├── detection/
│   ├── utils.py          # process_latest_remote_image()
│   ├── management/
│   │   └── commands/
│   │       └── check_images.py # Management command
│   └── views.py          # run_model() function
├── utils/
│   ├── email_utils.py    # send_action_notification()
│   └── sensor_utils.py   # should_send_sensor_email()
├── SENSOR_API_GUIDE.md   # Complete API documentation
└── IMPLEMENTATION_SUMMARY.md # This file
```

## API Endpoints Summary

| Endpoint | Method | Purpose | Authentication |
|----------|--------|---------|-----------------|
| `/sensor-data/` | POST | Accept IoT sensor readings | Not required |
| `/home/?ajax=1` | GET | Fetch real-time sensor + app data | Required |
| `/crop-recommendation/` | POST | Recommend crop via API | Required |
| `/crop_api/` | POST | Recommend crop via form | Required |
| `/api/update-set/` | POST | Control motor (proxy) | Required |
| `/api/read/` | GET | Read motor state (proxy) | Required |

## External APIs Used

1. **Sensor Data**: `https://shekharpatil202.pythonanywhere.com/get-latest/`
   - Returns: temperature, humidity, air_quality, moisture

2. **Motor Control**: `https://shekharpatil202.pythonanywhere.com/api/update-set/`
   - Endpoint to set motor state

3. **Motor Status**: `https://shekharpatil202.pythonanywhere.com/api/read/`
   - Returns: set_state (1=ON, 0=OFF)

4. **Remote Camera**: `https://shekharpatil2004.pythonanywhere.com/photos/`
   - HTML page with image tags
   - Used for automatic disease detection

## Configuration

### Django Settings Required
```python
# settings.py

INSTALLED_APPS = [
    'django.contrib.contenttypes',
    'django.contrib.auth',
    # ... other apps
    'accounts',
    'crop_api',
    'detection',
    'camera',
]

# Cache configuration (for sensor throttling and detection results)
CACHES = {
    'default': {
        'BACKEND': 'django.core.cache.backends.locmem.LocMemCache',
        'LOCATION': 'unique-snowflake',
    }
}

# Email configuration
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = 'your-email@gmail.com'
EMAIL_HOST_PASSWORD = 'your-app-password'
DEFAULT_FROM_EMAIL = 'your-email@gmail.com'
```

## Testing

### Test Sensor Data Endpoint
```bash
# Using curl
curl -X POST http://localhost:8000/sensor-data/ \
  -H "Content-Type: application/json" \
  -d '{"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}'
```

### Test Home Page AJAX
```javascript
// In browser console
fetch('/home/?ajax=1')
  .then(r => r.json())
  .then(d => console.log(d))
```

### Test Crop Recommendation
```bash
# Visit http://localhost:8000/crop_api/ and submit the form
# Or use API:
curl -X POST http://localhost:8000/crop-recommendation/ \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"temperature": 28, "humidity": 65, "nitrogen": 90, "phosphorus": 42, "potassium": 43}'
```

### Run Disease Detection
```bash
python manage.py check_images
```

## Features Implemented

✅ **Sensor Data Collection**: IoT devices can POST readings to `/sensor-data/`
✅ **Email Notifications**: Throttled to 5 minutes per user to prevent spam
✅ **Real-time Homepage**: Displays latest sensor, crop, disease, camera, and motor data
✅ **Crop Recommendations**: Persistent storage with database save
✅ **Automatic Disease Detection**: Scheduled detection from remote camera images
✅ **Live Data Integration**: Form fetches latest sensor values from external API
✅ **Error Handling**: Proper HTTP status codes and error messages
✅ **Cross-app Data Sharing**: Cache + database for multi-app coordination
✅ **Motor Control**: Proxy endpoints for irrigation system
✅ **Management Commands**: Periodic disease detection via `python manage.py check_images`

## Future Enhancements

- [ ] Add field validation for sensor data (min/max ranges)
- [ ] Implement rate limiting for `/sensor-data/` endpoint
- [ ] Add IP whitelisting for IoT devices
- [ ] Database logging for all sensor readings (TimescaleDB for time-series)
- [ ] GraphQL API for sensor data queries
- [ ] WebSocket for real-time sensor updates
- [ ] Machine learning models for crop prediction improvement
- [ ] SMS notifications for critical alerts
- [ ] Multi-language support for notifications
- [ ] Role-based access control for different users/farms

## Troubleshooting

### Issue: `should_send_sensor_email` not defined
**Solution**: Ensure `utils/sensor_utils.py` is created and imported in accounts/views.py

### Issue: `send_action_notification` not defined
**Solution**: Ensure `utils/email_utils.py` is created and imported in accounts/views.py

### Issue: Recommendation model not found
**Solution**: Run migrations: `python manage.py migrate crop_api`

### Issue: Email not sending
**Solution**: 
- Check EMAIL configuration in settings.py
- Verify email provider credentials
- Check Django console for error messages

### Issue: Cache not working
**Solution**: Ensure CACHES is configured in settings.py (defaults to local memory cache)

## Version Information

- Django: 5.2.7
- Python: 3.x
- Database: SQLite (default)
- Cache: Django locmem (in-memory)

## Contact & Support

For issues or questions, refer to:
- `SENSOR_API_GUIDE.md` - Detailed API documentation
- `accounts/views.py` - Core sensor logic
- `utils/sensor_utils.py` - Notification throttling
- `crop_api/models.py` - Data persistence
- `detection/utils.py` - Disease detection workflow
