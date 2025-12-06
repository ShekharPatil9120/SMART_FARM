# Quick Start Guide - Sensor Data API

## 🚀 Getting Started in 5 Minutes

### Step 1: Start the Django Server
```bash
cd c:\Users\ashwi\user_dashboard
python manage.py runserver
```

Expected output:
```
Starting development server at http://127.0.0.1:8000/
```

### Step 2: Test the Endpoint (Windows CMD)
Open a new Command Prompt and run:

```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"
```

### Expected Response ✅
```json
{
    "status": "success",
    "message": "Sensor data received"
}
```

### Step 3: Check Homepage Display
1. Go to `http://localhost:8000/home/` (after login)
2. You'll see the sensor data displayed in real-time

---

## 📋 API Summary

### Endpoint
```
POST /sensor-data/
```

### Request Format
```json
{
    "temperature": 28.5,
    "humidity": 65.2,
    "moisture": 45.0,
    "air_quality": 150
}
```

### Response
```json
{
    "status": "success",
    "message": "Sensor data received"
}
```

### HTTP Status Codes
- ✅ `200 OK` - Data received successfully
- ❌ `400 Bad Request` - Invalid JSON format
- ❌ `405 Method Not Allowed` - Wrong HTTP method (use POST)

---

## 🔧 Copy-Paste Commands

### Windows CMD
```cmd
@REM Simple test
curl -X POST http://localhost:8000/sensor-data/ -H "Content-Type: application/json" -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"

@REM With response saved
curl -X POST http://localhost:8000/sensor-data/ -H "Content-Type: application/json" -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}" -o response.json && type response.json
```

### Windows PowerShell
```powershell
# Simple test
$body = @{temperature=28.5;humidity=65.2;moisture=45.0;air_quality=150} | ConvertTo-Json
Invoke-WebRequest -Uri "http://localhost:8000/sensor-data/" -Method POST -ContentType "application/json" -Body $body

# With error handling
try {
    $response = Invoke-WebRequest -Uri "http://localhost:8000/sensor-data/" `
        -Method POST `
        -ContentType "application/json" `
        -Body ($body)
    Write-Host "✓ Success: $($response.StatusCode)"
    $response.Content
} catch {
    Write-Host "✗ Failed: $($_.Exception.Message)"
}
```

---

## 📁 Files Created/Modified

### ✅ Created Files
- `SENSOR_API_GUIDE.md` - Complete API documentation
- `CURL_REFERENCE.md` - Curl command examples
- `IMPLEMENTATION_SUMMARY.md` - Full implementation overview

### ✅ Modified Files
- `accounts/views.py` - Added `sensor_data_endpoint()` function
- `accounts/urls.py` - Added `/sensor-data/` route
- `accounts/views.py` - Added imports for new functions

---

## 🔌 Integration Examples

### Python (Periodic Sensor Submission)
```python
import requests
import time
from datetime import datetime

def send_sensor_reading():
    url = "http://localhost:8000/sensor-data/"
    data = {
        "temperature": 28.5,
        "humidity": 65.2,
        "moisture": 45.0,
        "air_quality": 150
    }
    response = requests.post(url, json=data)
    print(f"[{datetime.now()}] {response.json()}")

# Send every 5 minutes
while True:
    send_sensor_reading()
    time.sleep(300)
```

### JavaScript (Browser/Node.js)
```javascript
async function sendSensorData() {
    const response = await fetch("http://localhost:8000/sensor-data/", {
        method: "POST",
        headers: {"Content-Type": "application/json"},
        body: JSON.stringify({
            temperature: 28.5,
            humidity: 65.2,
            moisture: 45.0,
            air_quality: 150
        })
    });
    const data = await response.json();
    console.log(data);
}

sendSensorData();
```

### Arduino/ESP8266 (C++)
```cpp
#include <WiFi.h>
#include <HTTPClient.h>

void sendSensorData() {
    HTTPClient http;
    http.begin("http://your-ip:8000/sensor-data/");
    http.addHeader("Content-Type", "application/json");
    
    String payload = "{\"temperature\":28.5,\"humidity\":65.2,\"moisture\":45.0,\"air_quality\":150}";
    int httpCode = http.POST(payload);
    
    Serial.println(http.getString());
    http.end();
}
```

---

## 🐛 Common Issues & Solutions

### ❌ "Connection refused"
```
Solution: 
1. Make sure Django is running: python manage.py runserver
2. Check port 8000 is not in use: netstat -ano | findstr :8000
3. Try different port: python manage.py runserver 0.0.0.0:8001
```

### ❌ "Invalid JSON" error
```
Solution:
1. Check JSON is properly formatted
2. Escape quotes correctly: \"key\": \"value\"
3. Use PowerShell instead of CMD (better JSON handling)
4. Use Python/JavaScript for complex data
```

### ❌ "404 Not Found"
```
Solution:
1. Verify URL: /sensor-data/ (with trailing slash)
2. Ensure accounts/urls.py has the route
3. Check Django is restarted after code changes
```

### ❌ Email not sending
```
Solution:
1. Check settings.py EMAIL configuration
2. Verify email credentials
3. Enable "Less secure app access" for Gmail
4. Check spam folder
```

---

## 📊 What Happens With Your Data

1. **Received** - Endpoint accepts JSON data
2. **Validated** - JSON format is checked
3. **Cached** - Data stored in Django cache (1 hour)
4. **Displayed** - Shown on home page via AJAX
5. **Notified** - Email sent if sensor values change (throttled to 5 min)
6. **Archived** - Can be saved to database later

---

## 🔐 Security Notes

✅ **Endpoint Security**
- `@csrf_exempt` allows IoT devices without CSRF tokens
- Uses `@require_http_methods(["POST"])` to restrict POST only
- Validates JSON format before processing

⚠️ **Production Recommendations**
- Use HTTPS instead of HTTP
- Add rate limiting to prevent spam
- Implement IP whitelisting for known IoT devices
- Add authentication tokens for sensitive data
- Validate sensor value ranges

---

## 📞 Need Help?

1. **API Questions** → See `SENSOR_API_GUIDE.md`
2. **Curl Examples** → See `CURL_REFERENCE.md`
3. **Full Implementation** → See `IMPLEMENTATION_SUMMARY.md`
4. **Code Issues** → Check `accounts/views.py` and `accounts/urls.py`

---

## ✨ What's Next?

- [ ] Set up automatic sensor submissions from IoT devices
- [ ] Monitor sensor data trends on dashboard
- [ ] Configure email alerts for abnormal readings
- [ ] Create database logging for historical data
- [ ] Add data visualization with charts
- [ ] Set up automatic crop recommendations based on sensor data

**Happy farming! 🌾**
