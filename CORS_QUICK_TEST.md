# Quick Test: CORS Proxy Solution

## 🚀 Test in 3 Steps

### Step 1: Start Django
```bash
python manage.py runserver
```
Output should show:
```
Starting development server at http://127.0.0.1:8000/
```

### Step 2: Test Proxy Endpoint via curl

Windows CMD:
```cmd
curl http://127.0.0.1:8000/crop_api/get-live-sensors/
```

Expected response:
```json
{"temperature": 28.5, "humidity": 65.2, "moisture": 45.0, "air_quality": 150}
```

### Step 3: Test from Browser

1. Open browser: `http://127.0.0.1:8000/crop_api/`
2. Click **"Fetch Live Data"** button
3. ✅ Form fields auto-fill with sensor data
4. ✅ Alert shows success message

---

## ✅ Expected Results

### Successful Flow
```
Browser
  ↓
Click "Fetch Live Data" button
  ↓
fetch('/crop_api/get-live-sensors/')
  ↓
Your Django Proxy Endpoint
  ↓
requests.get(external_url)
  ↓
External API Returns Data
  ↓
Django Returns JSON
  ↓
Browser fills form fields
  ↓
Alert: "✅ Live data loaded!"
  ↓
SUCCESS ✨
```

### Error Cases

**If external API is down:**
```json
{"error": "Connection error"}
```
Alert: `❌ Error: Connection error. Please try again.`

**If request times out:**
```json
{"error": "Request timeout"}
```
Alert: `❌ Error: Request timeout. Please try again.`

---

## 🐛 Troubleshooting

### Issue 1: 404 Not Found on `/crop_api/get-live-sensors/`

**Problem:**
```
Failed to load http://127.0.0.1:8000/crop_api/get-live-sensors/
Status: 404
```

**Solution:**
- Verify `crop_api/urls.py` has the proxy route
- Check that `get_live_sensor_data` function is imported
- Restart Django server

### Issue 2: Module not found (requests)

**Error:**
```
ModuleNotFoundError: No module named 'requests'
```

**Solution:**
```bash
pip install requests
```

### Issue 3: Form fields don't auto-fill

**Check 1**: Open browser console (F12)
- Should NOT see CORS error
- Should see successful fetch request

**Check 2**: Verify API endpoint returns data
```bash
curl http://127.0.0.1:8000/crop_api/get-live-sensors/
```

**Check 3**: Check HTML element IDs match
```javascript
// JavaScript looks for these IDs:
document.getElementById('id_temperature')
document.getElementById('id_humidity')
document.getElementById('id_air_quality')

// Your HTML must have:
<input id="id_temperature" ...>
<input id="id_humidity" ...>
<input id="id_air_quality" ...>
```

### Issue 4: External API is unreachable

**Error in proxy:**
```json
{"error": "Connection error"}
```

**Solution:**
- Check internet connection
- Verify external API is running: `curl https://shekharpatil202.pythonanywhere.com/get-latest/`
- Check URL spelling in `get_live_sensor_data()`

---

## 📊 Monitoring

### View Django Logs

When you click "Fetch Live Data", you should see in Django console:
```
[10/Dec/2025 14:32:15] "GET /crop_api/get-live-sensors/ HTTP/1.1" 200
```

Status codes:
- `200` = Success ✅
- `500` = Server error (external API problem)
- `503` = Connection error
- `504` = Timeout

### Check Browser Network Tab

1. Open Developer Tools: `F12`
2. Go to "Network" tab
3. Click "Fetch Live Data" button
4. You should see:
   ```
   Request: GET /crop_api/get-live-sensors/
   Status: 200 OK
   Response: JSON with temperature, humidity, etc.
   ```

---

## 🎯 Verification Checklist

Run through these checks:

- [ ] Django server running (`python manage.py runserver`)
- [ ] Can access `http://127.0.0.1:8000/crop_api/` in browser
- [ ] Proxy endpoint responds to curl: `curl http://127.0.0.1:8000/crop_api/get-live-sensors/`
- [ ] Curl returns JSON with sensor data (not HTML error)
- [ ] "Fetch Live Data" button is clickable
- [ ] Clicking button shows "Fetching..." state
- [ ] Button returns to normal after 2-3 seconds
- [ ] Form fields populate with temperature, humidity, air_quality
- [ ] Browser console has NO CORS errors
- [ ] Django console shows GET request with status 200

If all checks pass ✅, the system is working correctly!

---

## 🔍 Deep Dive Debugging

### Option 1: Check Django Shell

```bash
python manage.py shell
```

```python
# Test if external API works
import requests
resp = requests.get('https://shekharpatil202.pythonanywhere.com/get-latest/')
print(f"Status: {resp.status_code}")
print(f"Data: {resp.json()}")

# Expected output:
# Status: 200
# Data: {'temperature': 28.5, 'humidity': 65.2, ...}
```

### Option 2: Check Proxy Endpoint Directly

```bash
# Via curl
curl -i http://127.0.0.1:8000/crop_api/get-live-sensors/

# Via Python
import requests
resp = requests.get('http://127.0.0.1:8000/crop_api/get-live-sensors/')
print(f"Status: {resp.status_code}")
print(f"Headers: {dict(resp.headers)}")
print(f"Body: {resp.text}")
```

### Option 3: Add Debug Logging

Update `crop_api/views.py`:

```python
def get_live_sensor_data(request):
    print(f"[DEBUG] Proxy request received")
    try:
        external_url = "https://shekharpatil202.pythonanywhere.com/get-latest/"
        print(f"[DEBUG] Calling external API: {external_url}")
        
        response = requests.get(external_url, timeout=5)
        print(f"[DEBUG] External API response: {response.status_code}")
        
        if response.status_code == 200:
            data = response.json()
            print(f"[DEBUG] Returning data: {data}")
            return JsonResponse(data)
        else:
            print(f"[DEBUG] External API error: {response.status_code}")
            return JsonResponse({"error": "External API error"}, status=500)
    except Exception as e:
        print(f"[DEBUG] Exception: {e}")
        return JsonResponse({"error": str(e)}, status=500)
```

Then check Django console for debug messages.

---

## 📝 Summary

| Item | Status |
|------|--------|
| **Proxy Endpoint** | ✅ `/crop_api/get-live-sensors/` |
| **CORS Issue** | ✅ Fixed (uses server proxy) |
| **Error Handling** | ✅ Comprehensive |
| **Browser Support** | ✅ All modern browsers |
| **Performance** | ⚠️ Slightly slower (but works!) |

**Start with Step 1-3 above and verify each step!** 🚀
