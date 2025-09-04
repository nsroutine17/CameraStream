# CameraStream

A minimal Android app that streams the device camera over HTTP (MJPEG).  
View the stream from another device using a web browser in the same LAN.

## Features
- Uses CameraX to capture frames
- Runs a tiny HTTP server (NanoHTTPD)
- Streams MJPEG over LAN
- No third-party streaming apps needed

## Usage
1. Install the APK on Phone A (camera server).  
2. Launch the app → it will display camera preview.  
3. From Phone B (or any browser in the same Wi-Fi), open:  
   ```
   http://<PhoneA-IP>:8080/stream
   ```

## Build
This repo includes GitHub Actions CI. When you push to GitHub:
- APK will be built automatically
- Download from **Actions → Artifacts**

## Local Build (optional)
If you want to build locally:
```bash
./gradlew assembleDebug
```
The APK will be in:
```
app/build/outputs/apk/debug/app-debug.apk
```
