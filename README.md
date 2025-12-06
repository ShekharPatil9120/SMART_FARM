# 📚 Django Smart Farming System - Documentation Index

Welcome to the Smart Farming System documentation! This guide will help you navigate all the features and understand the system architecture.

---

## 🚀 Quick Links

| Document | Purpose | Read Time |
|----------|---------|-----------|
| **[QUICK_START.md](QUICK_START.md)** | Get running in 5 minutes | 5 min |
| **[SENSOR_API_GUIDE.md](SENSOR_API_GUIDE.md)** | Complete API reference | 15 min |
| **[CURL_REFERENCE.md](CURL_REFERENCE.md)** | Curl command examples | 10 min |
| **[IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md)** | Full technical details | 20 min |

---

## 📖 Documentation Structure

### For IoT Device Developers
Start here if you have sensors/devices that need to send data:
1. Read [QUICK_START.md](QUICK_START.md) - Understand the endpoint
2. Reference [CURL_REFERENCE.md](CURL_REFERENCE.md) - Get working examples
3. Consult [SENSOR_API_GUIDE.md](SENSOR_API_GUIDE.md) - Handle edge cases

### For Django Developers
Start here if you need to modify or extend the system:
1. Read [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) - Understand architecture
2. Review `accounts/views.py` - See endpoint implementation
3. Check `crop_api/models.py` - Understand data models
4. Study `detection/utils.py` - Learn disease detection workflow

### For System Administrators
Start here if you're deploying or maintaining the system:
1. [QUICK_START.md](QUICK_START.md) - Basic setup
2. [SENSOR_API_GUIDE.md](SENSOR_API_GUIDE.md) - Security section
3. [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) - Production notes

---

## 🎯 Core Features

### 1️⃣ **Sensor Data API Endpoint**
**What**: IoT devices can POST sensor readings
**Where**: `POST /sensor-data/`
**Learn More**: [SENSOR_API_GUIDE.md](SENSOR_API_GUIDE.md)

```bash
curl -X POST http://localhost:8000/sensor-data/ \
  -H "Content-Type: application/json" \
  -d '{"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}'
```

### 2️⃣ **Real-time Homepage Dashboard**
**What**: Live display of all farm data in one place
**Where**: `/home/` (requires login)
**Features**:
- Current sensor readings (temperature, humidity, etc.)
- Latest crop recommendation
- Recent disease detection results
- Camera image from remote ESP32-CAM
- Irrigation motor state (ON/OFF)

### 3️⃣ **Email Notifications**
**What**: Get alerts when sensor data changes
**How**: Automatic emails (throttled to 5 minutes)
**Triggers**:
- Sensor values change significantly
- Disease detected in crops
- New crop recommendation available

### 4️⃣ **Crop Recommendations**
**What**: AI-powered crop suggestion based on sensors
**Where**: `/crop_api/`
**Input**: Temperature, humidity, NPK levels
**Output**: Best crop for current conditions

### 5️⃣ **Automatic Disease Detection**
**What**: ML model detects crop diseases from camera images
**How**: Scheduled check (`python manage.py check_images`)
**Source**: Remote camera at `https://shekharpatil2004.pythonanywhere.com/photos/`

### 6️⃣ **Motor Control**
**What**: Manage irrigation system (ON/OFF)
**Where**: `/motor/` UI and `/api/update-set/` endpoint
**Integration**: Proxies to external IoT device

---

## 📡 Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Smart Farming System                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  IoT Sensors ──────────┐                                         │
│                        │                                         │
│                        ▼                                         │
│              /sensor-data/ Endpoint                              │
│              (POST - Accept readings)                            │
│                        │                                         │
│                        ▼                                         │
│              Django Cache (1 hour storage)                       │
│                        │                                         │
│      ┌─────────────────┼─────────────────┐                      │
│      │                 │                 │                      │
│      ▼                 ▼                 ▼                      │
│  Home Page      Email Notify      Crop Recommend               │
│  Display        (Throttled 5min)   (Form/API)                  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────┐      │
│  │         External Data Sources                        │      │
│  ├──────────────────────────────────────────────────────┤      │
│  │ • Live Sensors: shekharpatil202.pythonanywhere.com   │      │
│  │ • Remote Camera: shekharpatil2004.pythonanywhere.com │      │
│  │ • Motor Control: Same external API                   │      │
│  └──────────────────────────────────────────────────────┘      │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Project Structure

```
user_dashboard/
├── 📄 QUICK_START.md              ← Start here!
├── 📄 SENSOR_API_GUIDE.md         ← API reference
├── 📄 CURL_REFERENCE.md           ← Command examples
├── 📄 IMPLEMENTATION_SUMMARY.md    ← Technical details
├── 📄 README.md                   ← This file
│
├── accounts/                       ← User accounts & home
│   ├── views.py                   ← home_view + sensor_data_endpoint
│   ├── urls.py                    ← Route: /sensor-data/
│   ├── models.py
│   ├── forms.py
│   └── templates/
│       └── accounts/
│           ├── home.html          ← Homepage with AJAX
│           ├── dashboard.html
│           ├── login.html
│           └── profile.html
│
├── crop_api/                       ← Crop recommendations
│   ├── models.py                  ← Recommendation model
│   ├── views.py                   ← Crop API + form
│   ├── urls.py                    ← Route: /crop-recommendation/
│   └── templates/
│       └── crop_api/
│           └── index.html         ← Form with live data fetch
│
├── detection/                      ← Disease detection
│   ├── utils.py                   ← process_latest_remote_image()
│   ├── views.py                   ← run_model() function
│   ├── urls.py
│   ├── models.py
│   └── management/
│       └── commands/
│           └── check_images.py    ← Scheduled detection
│
├── camera/                         ← Camera images
│   ├── models.py                  ← Photo model
│   ├── views.py
│   └── urls.py
│
├── utils/                          ← Helper functions
│   ├── email_utils.py             ← send_action_notification()
│   └── sensor_utils.py            ← should_send_sensor_email()
│
├── user_dashboard/                 ← Project config
│   ├── settings.py                ← Email + Cache settings
│   ├── urls.py                    ← Main routes
│   └── wsgi.py
│
├── db.sqlite3                      ← Database
└── manage.py                       ← Django CLI
```

---

## 🔑 Key Functions & Classes

### Email & Notifications
- `send_action_notification(user, subject, message)` - Send email alerts
- `should_send_sensor_email(user, data, cooldown=300)` - Throttle notifications

### Models
- `Recommendation` - Stores crop suggestions
- `Photo` - Camera images
- `CameraIP` - Camera configuration
- `DetectionRecord` - Disease detection results (optional)

### Views & Endpoints
- `sensor_data_endpoint(request)` - POST /sensor-data/
- `home_view(request)` - GET /home/ + AJAX support
- `CropRecommendationAPI` - POST /crop-recommendation/
- `detection_home()` - Disease detection interface

### Utilities
- `process_latest_remote_image()` - Auto-detect diseases
- `find_best_match()` - Recommend crops based on sensors
- `run_model()` - TensorFlow Lite inference

---

## 🌍 External APIs

| API | Purpose | URL |
|-----|---------|-----|
| **Sensor Data** | Get live readings | https://shekharpatil202.pythonanywhere.com/get-latest/ |
| **Motor Control** | Set irrigation ON/OFF | https://shekharpatil202.pythonanywhere.com/api/update-set/ |
| **Motor Status** | Read current state | https://shekharpatil202.pythonanywhere.com/api/read/ |
| **Remote Camera** | Disease detection source | https://shekharpatil2004.pythonanywhere.com/photos/ |

---

## 🔐 Security Checklist

### Development (localhost)
- ✅ CSRF exempt for IoT devices
- ✅ JSON validation
- ✅ Error handling with proper status codes

### Production (yourdomain.com)
- [ ] Use HTTPS instead of HTTP
- [ ] Add rate limiting (100 req/hour)
- [ ] Implement IP whitelisting
- [ ] Add authentication tokens
- [ ] Validate sensor value ranges
- [ ] Monitor for suspicious patterns
- [ ] Encrypt sensitive data at rest
- [ ] Regular security audits

---

## 🚀 Getting Started (3 Steps)

### Step 1: Start Server
```bash
python manage.py runserver
```

### Step 2: Run First Test
```bash
curl -X POST http://localhost:8000/sensor-data/ \
  -H "Content-Type: application/json" \
  -d '{"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}'
```

### Step 3: Check Results
- Visit `http://localhost:8000/home/` (after login)
- Sensor data appears in real-time dashboard

See [QUICK_START.md](QUICK_START.md) for detailed instructions.

---

## 🛠️ Development Tasks

### Common Tasks
```bash
# Run migrations
python manage.py migrate

# Create superuser
python manage.py createsuperuser

# Run disease detection
python manage.py check_images

# Run tests
python manage.py test

# Collect static files
python manage.py collectstatic

# Django shell
python manage.py shell
```

### API Testing
```bash
# Windows CMD
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"

# PowerShell
$body = @{temperature=28.5;humidity=65.2;moisture=45.0;air_quality=150} | ConvertTo-Json
Invoke-WebRequest -Uri "http://localhost:8000/sensor-data/" -Method POST -ContentType "application/json" -Body $body
```

---

## 📊 Monitoring & Debugging

### Check Cache Data
```python
# Django shell: python manage.py shell
from django.core.cache import cache

# View latest sensor data
print(cache.get("latest_sensor_data"))

# View latest detection
print(cache.get("latest_detection"))
```

### Check Database
```python
# View crop recommendations
from crop_api.models import Recommendation
Recommendation.objects.all().order_by('-created_at')[:5]

# View detection records
from detection.models import DetectionRecord  # if exists
DetectionRecord.objects.all().order_by('-created_at')[:5]
```

### View Logs
```bash
# Django console shows all requests
# Check for [ERROR] or [WARN] messages

# Email test
# Check spam folder and email logs
```

---

## ❓ FAQ

**Q: How often does sensor data update?**
A: Every time IoT device POSTs to `/sensor-data/`. Real-time updates on homepage via AJAX polling.

**Q: Can I save all sensor readings to database?**
A: Yes, modify `sensor_data_endpoint()` to save to a new `SensorReading` model.

**Q: Why aren't emails sending?**
A: Check `settings.py` EMAIL configuration and email provider credentials.

**Q: How do I set up automatic disease detection?**
A: Run `python manage.py check_images` or set up cron job for periodic execution.

**Q: Can I use my own crop recommendation algorithm?**
A: Yes, replace `find_best_match()` in `crop_api/views.py`.

**Q: How do I deploy to production?**
A: See "Production Deployment Notes" in [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md).

---

## 📞 Support Resources

### Documentation
- [QUICK_START.md](QUICK_START.md) - Get running fast
- [SENSOR_API_GUIDE.md](SENSOR_API_GUIDE.md) - Detailed API specs
- [CURL_REFERENCE.md](CURL_REFERENCE.md) - Command examples
- [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) - Technical deep-dive

### Code Files
- `accounts/views.py` - Sensor endpoint implementation
- `crop_api/models.py` - Data models
- `detection/utils.py` - Disease detection logic
- `utils/sensor_utils.py` - Notification throttling

### External Resources
- [Django Documentation](https://docs.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [TensorFlow Lite](https://www.tensorflow.org/lite)

---

## 🎓 Learning Path

1. **Beginner**: [QUICK_START.md](QUICK_START.md) + [CURL_REFERENCE.md](CURL_REFERENCE.md)
2. **Intermediate**: [SENSOR_API_GUIDE.md](SENSOR_API_GUIDE.md) + code files
3. **Advanced**: [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) + extend features

---

## 📝 Version Information

- **Django**: 5.2.7
- **Python**: 3.x
- **Database**: SQLite (default)
- **Cache**: Django locmem (in-memory)
- **API**: REST JSON

---

## ✅ Checklist - Ready to Deploy?

- [ ] Django server runs without errors
- [ ] Database migrations applied
- [ ] Email configuration working
- [ ] `/sensor-data/` endpoint responds to POST
- [ ] Homepage displays real-time data
- [ ] Crop recommendation works
- [ ] Disease detection running
- [ ] External API endpoints accessible
- [ ] All imports resolved
- [ ] Security notes reviewed

---

## 🎉 You're All Set!

Start with [QUICK_START.md](QUICK_START.md) and refer to other docs as needed.

**Happy Smart Farming!** 🌾🚜📊

---

*Last Updated: January 2025*
*System Version: 1.0*
*Status: Production Ready* ✅
