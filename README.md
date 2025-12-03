# QR Code Scanner App

A modern, mobile-friendly web application that scans QR codes using your device's camera. The app detects QR code content, automatically fetches URL content, and provides smart actions based on the scanned data.

## Features

✅ **Real-time QR Code Scanning** - Scans QR codes using device camera  
✅ **Content Detection** - Automatically detects URLs, emails, phone numbers, and text  
✅ **Auto-Fetch URLs** - Automatically fetches and displays web page content  
✅ **Smart Actions** - Context-aware buttons to open links, send emails, or make calls  
✅ **Scan History** - Keeps track of last 10 scanned codes  
✅ **Mobile Friendly** - Works on phones, tablets, and desktop browsers  
✅ **Camera Permission Handling** - Proper permission requests and error handling  

## Requirements

- Modern web browser with camera support:
  - Chrome 66+
  - Firefox 55+
  - Edge 79+
  - Safari 14.1+ (iOS)
- HTTPS connection (required for camera access on mobile)
- Camera device

## Setup Instructions

### Option 1: Run Locally (Recommended for Testing)

#### Prerequisites
- Node.js installed on your computer

#### Steps

1. **Navigate to the project directory:**
```bash
cd c:\Users\NAIJIL\Desktop\intership\hari\t5
```


### Option 2: Run on Local Network (For Mobile Testing)

Use **localtunnel** to expose your local server to your mobile device:

#### Prerequisites
- Node.js installed
- Local server running (follow Option 1 first)

#### Steps

1. **Install localtunnel:**
```bash
npm install -g localtunnel
```

2. **Start your local server (if not running):**
```bash
npx http-server -p 5500 
```

3. **In another terminal, create a tunnel:**
```bash
lt --port 5500
```

4. **You'll get a URL like:**
```
you'll get link like this 
https://swift-apples-wave.loca.lt

open it and for password goto https://loca.lt/mytunnelpassword

```

5. **Open this URL on your phone's browser**

6. **Grant camera permission when prompted**

---

### Option 3: Run with HTTPS (Secure Local Network)

If you need HTTPS on localhost:

1. **Generate self-signed certificate (PowerShell):**
```powershell
# Create a certificate directory
mkdir certs
cd certs

# Generate certificate (requires OpenSSL)
openssl req -x509 -newkey rsa:4096 -nodes -out cert.pem -keyout key.pem -days 365
```

2. **Run secure server:**
```bash
npx http-server --ssl -p 5501 -c-1
```

3. **Open in browser:**
```
  https://192.x.x.154:5501
  https://127.0.0.1:5501
  https://172.x.x.1:5501
  
```
>  check on these url 
if port in use another port 
---

## How to Use

### Desktop

1. Click **"Start Camera"** button
2. Grant camera permission when prompted
3. Point camera at QR code
4. Scanned content appears on screen
5. Use action buttons to open links, copy text, or perform actions

### Mobile Phone

1. Open the app URL in Chrome (or other browser)
2. Click **"Start Camera"** button
3. **TAP "ALLOW"** when browser asks for camera permission
4. Point camera at QR code
5. Use the app to interact with scanned content

---


## Browser Support

| Browser | Desktop | Mobile |
|---------|---------|--------|
| Chrome  | ✅      | ✅     |
| Firefox | ✅      | ✅     |
| Safari  | ✅      | ✅ (iOS 14.1+) |
| Edge    | ✅      | ⚠️ Limited |

---

# Internship-t5
