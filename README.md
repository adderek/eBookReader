# Empty

My project is private (for now)

Documentation is public

build:

docker compose run --rm android-builder ./gradlew assembleDebug && 
IP=$(waydroid status | grep "IP address" | awk '{print $NF}') && 
adb connect ${IP}:5555 && 
APK=$(find app/build/outputs/apk/debug -name "*.apk" | head -n 1) && 
adb install -r "$APK"