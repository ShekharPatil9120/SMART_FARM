# Quick Curl Reference - Sensor Data API

## Windows CMD Commands

### Simple POST Request
```cmd
curl -X POST http://localhost:8000/sensor-data/ -H "Content-Type: application/json" -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"
```

### With Line Breaks (Multiline)
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"
```

### Save Response to File
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}" ^
  -o response.json
```

### Include HTTP Status Code
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}" ^
  -w "\nStatus: %%{http_code}\n"
```

### Test with Invalid JSON (Error Case)
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{invalid json}"
```

---

## Windows PowerShell Commands

### Simple POST Request
```powershell
curl -X POST http://localhost:8000/sensor-data/ -H "Content-Type: application/json" -d '{"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}'
```

### Using Invoke-WebRequest (Recommended)
```powershell
$uri = "http://localhost:8000/sensor-data/"
$body = @{
    temperature = 28.5
    humidity = 65.2
    moisture = 45.0
    air_quality = 150
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri -Method POST -ContentType "application/json" -Body $body
Write-Host "Status: $($response.StatusCode)"
Write-Host "Response: $($response.Content)"
```

### With Error Handling
```powershell
$uri = "http://localhost:8000/sensor-data/"
$body = @{
    temperature = 28.5
    humidity = 65.2
    moisture = 45.0
    air_quality = 150
} | ConvertTo-Json

try {
    $response = Invoke-WebRequest -Uri $uri -Method POST -ContentType "application/json" -Body $body -ErrorAction Stop
    Write-Host "✓ Success (Status: $($response.StatusCode))"
    $response.Content | ConvertFrom-Json | Format-List
} catch {
    Write-Host "✗ Error: $($_.Exception.Message)"
    Write-Host "Status: $($_.Exception.Response.StatusCode.Value)"
}
```

### Save Response to File
```powershell
$uri = "http://localhost:8000/sensor-data/"
$body = @{
    temperature = 28.5
    humidity = 65.2
    moisture = 45.0
    air_quality = 150
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri $uri -Method POST -ContentType "application/json" -Body $body
$response.Content | Out-File -FilePath "response.json"
```

---

## Python Script Example

```python
#!/usr/bin/env python3
import requests
import json
import sys
from datetime import datetime

def send_sensor_data(url, temperature, humidity, moisture, air_quality):
    """
    Send sensor data to the Django endpoint
    """
    headers = {
        "Content-Type": "application/json"
    }
    
    payload = {
        "temperature": temperature,
        "humidity": humidity,
        "moisture": moisture,
        "air_quality": air_quality
    }
    
    try:
        response = requests.post(url, headers=headers, json=payload, timeout=5)
        print(f"[{datetime.now().strftime('%Y-%m-%d %H:%M:%S')}] Request sent")
        print(f"Status Code: {response.status_code}")
        print(f"Response: {json.dumps(response.json(), indent=2)}")
        return response.status_code == 200
    except requests.exceptions.RequestException as e:
        print(f"[ERROR] {e}")
        return False

if __name__ == "__main__":
    URL = "http://localhost:8000/sensor-data/"
    
    # Example data
    TEMPERATURE = 28.5
    HUMIDITY = 65.2
    MOISTURE = 45.0
    AIR_QUALITY = 150
    
    success = send_sensor_data(URL, TEMPERATURE, HUMIDITY, MOISTURE, AIR_QUALITY)
    sys.exit(0 if success else 1)
```

**Save as**: `send_sensor.py`
**Run**: `python send_sensor.py`

---

## JavaScript/Node.js Example

```javascript
// Node.js with fetch (Node 18+)
const url = "http://localhost:8000/sensor-data/";
const payload = {
    temperature: 28.5,
    humidity: 65.2,
    moisture: 45.0,
    air_quality: 150
};

fetch(url, {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify(payload)
})
.then(response => {
    console.log(`Status: ${response.status}`);
    return response.json();
})
.then(data => {
    console.log("Response:", JSON.stringify(data, null, 2));
})
.catch(error => {
    console.error("Error:", error);
});
```

**Save as**: `send_sensor.js`
**Run**: `node send_sensor.js`

---

## Batch File for Periodic Sensor Submissions (Windows)

```batch
@echo off
REM send_sensors.bat - Send sensor data every 5 minutes

setlocal enabledelayedexpansion

set URL=http://localhost:8000/sensor-data/
set INTERVAL=300

echo Sensor Data Sender Started at %date% %time%
echo Press Ctrl+C to stop.
echo.

:loop
REM Generate random sensor values (example)
set /a TEMP=%random% %% 40
set /a HUM=%random% %% 100
set /a MOIST=%random% %% 100
set /a AQI=%random:~-2% + 50

set PAYLOAD={"temperature": %TEMP%, "humidity": %HUM%, "moisture": %MOIST%, "air_quality": %AQI%}

echo [%date% %time%] Sending: %PAYLOAD%

curl -s -X POST %URL% ^
  -H "Content-Type: application/json" ^
  -d "%PAYLOAD%" ^
  -o nul

if %ERRORLEVEL% equ 0 (
    echo [OK] Data sent successfully
) else (
    echo [ERROR] Failed to send data
)

echo Waiting %INTERVAL% seconds...
timeout /t %INTERVAL% /nobreak

goto loop
```

**Save as**: `send_sensors.bat`
**Run**: `send_sensors.bat`

---

## Test Cases

### Test 1: Valid Request
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 25.5, \"humidity\": 60.0, \"moisture\": 50.0, \"air_quality\": 100}"
```
**Expected**: `{"status": "success", "message": "Sensor data received"}` (HTTP 200)

### Test 2: Invalid JSON
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{invalid json here}"
```
**Expected**: `{"status": "error", "message": "Invalid JSON"}` (HTTP 400)

### Test 3: Missing Fields (Still Works)
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 25.5}"
```
**Expected**: `{"status": "success", "message": "Sensor data received"}` (HTTP 200)

### Test 4: Wrong HTTP Method (GET)
```cmd
curl -X GET http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json"
```
**Expected**: Error (HTTP 405 Method Not Allowed)

---

## Troubleshooting

### Connection Refused
- **Problem**: `curl: (7) Failed to connect to localhost port 8000`
- **Solution**: 
  - Make sure Django is running: `python manage.py runserver`
  - Check if port 8000 is correct

### Timeout
- **Problem**: Request takes too long
- **Solution**: 
  - Check network connectivity
  - Ensure server is responding
  - Add timeout option to curl: `--max-time 10`

### 404 Not Found
- **Problem**: `HTTP 404 Not Found`
- **Solution**:
  - Verify URL path is `/sensor-data/` (with trailing slash)
  - Check accounts/urls.py has the route defined

### 403 Forbidden (CSRF Error)
- **Problem**: `CSRF verification failed`
- **Solution**: 
  - The endpoint uses `@csrf_exempt`, so this shouldn't occur
  - Check Django middleware settings

---

## Production Endpoints

Replace `localhost:8000` with your production domain:

```cmd
REM Development
set ENDPOINT=http://localhost:8000/sensor-data/

REM Production
set ENDPOINT=https://yourdomain.com/sensor-data/
```

Always use **HTTPS** in production!
