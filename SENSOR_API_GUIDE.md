# Sensor Data API Guide

## Endpoint
- **URL**: `http://localhost:8000/sensor-data/` (local) or `https://yourdomain.com/sensor-data/` (production)
- **Method**: POST
- **Content-Type**: application/json
- **Authentication**: Not required (uses `@csrf_exempt`)

## Request Format

### Expected JSON Payload
```json
{
    "temperature": 28.5,
    "humidity": 65.2,
    "moisture": 45.0,
    "air_quality": 150
}
```

### Field Descriptions
| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `temperature` | float | Temperature in Celsius | 28.5 |
| `humidity` | float | Humidity percentage (0-100) | 65.2 |
| `moisture` | float | Soil moisture percentage (0-100) | 45.0 |
| `air_quality` | int | Air quality index | 150 |

## Success Response
```json
{
    "status": "success",
    "message": "Sensor data received"
}
```
**HTTP Status Code**: 200 OK

## Error Responses

### Invalid JSON Format
```json
{
    "status": "error",
    "message": "Invalid JSON"
}
```
**HTTP Status Code**: 400 Bad Request

### Missing Required Fields
Note: Currently, the endpoint accepts any fields. It's recommended to include all four fields.

## CURL Commands (Windows CMD & PowerShell)

### Windows CMD
```cmd
curl -X POST http://localhost:8000/sensor-data/ ^
  -H "Content-Type: application/json" ^
  -d "{\"temperature\": 28.5, \"humidity\": 65.2, \"moisture\": 45.0, \"air_quality\": 150}"
```

### Windows PowerShell
```powershell
$body = @{
    temperature = 28.5
    humidity = 65.2
    moisture = 45.0
    air_quality = 150
} | ConvertTo-Json

Invoke-WebRequest -Uri "http://localhost:8000/sensor-data/" `
  -Method POST `
  -ContentType "application/json" `
  -Body $body
```

### PowerShell (One-liner)
```powershell
curl -X POST http://localhost:8000/sensor-data/ -H "Content-Type: application/json" -d '{"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}'
```

## Example Requests with Error Handling

### Windows CMD with Error Handling
```cmd
@echo off
setlocal enabledelayedexpansion

set URL=http://localhost:8000/sensor-data/
set PAYLOAD={"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}

echo [%date% %time%] Sending sensor data to %URL%
echo Payload: %PAYLOAD%

curl -X POST %URL% ^
  -H "Content-Type: application/json" ^
  -d "%PAYLOAD%" ^
  -w "\nHTTP Status: %%{http_code}\n" ^
  -o response.json

echo.
echo Response:
type response.json

if %ERRORLEVEL% neq 0 (
    echo [ERROR] Request failed with error code %ERRORLEVEL%
    exit /b 1
) else (
    echo [SUCCESS] Sensor data sent successfully
)
```

### PowerShell with Error Handling
```powershell
$url = "http://localhost:8000/sensor-data/"
$headers = @{"Content-Type" = "application/json"}
$body = @{
    temperature = 28.5
    humidity = 65.2
    moisture = 45.0
    air_quality = 150
} | ConvertTo-Json

Write-Host "Sending sensor data to $url"
Write-Host "Payload: $body"

try {
    $response = Invoke-WebRequest -Uri $url `
        -Method POST `
        -Headers $headers `
        -Body $body `
        -ErrorAction Stop
    
    Write-Host "HTTP Status: $($response.StatusCode)"
    Write-Host "Response: $($response.Content)"
    Write-Host "[SUCCESS] Sensor data sent successfully"
} catch {
    Write-Host "[ERROR] Request failed: $($_.Exception.Message)"
    Write-Host "HTTP Status: $($_.Exception.Response.StatusCode.Value)"
    exit 1
}
```

## Testing the Endpoint

### Method 1: Using Postman
1. Create a new POST request
2. URL: `http://localhost:8000/sensor-data/`
3. Set Headers:
   - `Content-Type`: `application/json`
4. Set Body (raw JSON):
   ```json
   {
       "temperature": 28.5,
       "humidity": 65.2,
       "moisture": 45.0,
       "air_quality": 150
   }
   ```
5. Click Send

### Method 2: Using Python
```python
import requests
import json

url = "http://localhost:8000/sensor-data/"
headers = {"Content-Type": "application/json"}
payload = {
    "temperature": 28.5,
    "humidity": 65.2,
    "moisture": 45.0,
    "air_quality": 150
}

try:
    response = requests.post(url, headers=headers, json=payload, timeout=5)
    print(f"HTTP Status: {response.status_code}")
    print(f"Response: {response.json()}")
except requests.exceptions.RequestException as e:
    print(f"Error: {e}")
```

### Method 3: Using Node.js/JavaScript
```javascript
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
    console.log(`HTTP Status: ${response.status}`);
    return response.json();
})
.then(data => {
    console.log("Response:", data);
})
.catch(error => {
    console.error("Error:", error);
});
```

## Data Retrieval

The sensor data sent to this endpoint is stored in Django cache with the key `latest_sensor_data` for 1 hour (3600 seconds).

### Access from Django
```python
from django.core.cache import cache

sensor_data = cache.get("latest_sensor_data")
if sensor_data:
    print(f"Temperature: {sensor_data.get('temperature')}")
    print(f"Humidity: {sensor_data.get('humidity')}")
    print(f"Moisture: {sensor_data.get('moisture')}")
    print(f"Air Quality: {sensor_data.get('air_quality')}")
```

## Integration with Home Page

The home page AJAX endpoint (`/home/?ajax=1`) already displays:
- Latest sensor readings (from external API: `https://shekharpatil202.pythonanywhere.com/get-latest/`)
- Latest crop recommendation
- Latest disease detection
- Camera image from remote ESP32-CAM
- Motor state

You can also use this endpoint to update the home page with locally received sensor data.

## Production Deployment Notes

1. **CSRF Protection**: The endpoint uses `@csrf_exempt` for IoT devices that cannot handle CSRF tokens. For browser-based requests, CSRF protection is still enforced elsewhere.

2. **Rate Limiting**: Consider implementing rate limiting for production:
   ```python
   from django_ratelimit.decorators import ratelimit
   
   @ratelimit(key='ip', rate='100/h', method='POST')
   @csrf_exempt
   @require_http_methods(["POST"])
   def sensor_data_endpoint(request):
       # ... existing code
   ```

3. **IP Whitelisting**: For enhanced security, whitelist trusted IoT device IPs:
   ```python
   ALLOWED_IOT_IPS = ['192.168.1.100', '192.168.1.101']
   
   def sensor_data_endpoint(request):
       client_ip = get_client_ip(request)
       if client_ip not in ALLOWED_IOT_IPS:
           return JsonResponse({"status": "error", "message": "IP not allowed"}, status=403)
       # ... rest of the code
   ```

4. **HTTPS**: Always use HTTPS in production to protect sensor data.

5. **Validation**: Add field validation:
   ```python
   def validate_sensor_data(data):
       if not isinstance(data.get('temperature'), (int, float)):
           return False, "Invalid temperature value"
       if not 0 <= data.get('humidity', 0) <= 100:
           return False, "Humidity must be between 0 and 100"
       return True, "Valid"
   ```
