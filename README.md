# Smart Home by Arslan.Tech.in: APK banane ka tarika (bina Android Studio)

GitHub free mein tumhare liye APK bana deta hai.

1. github.com par free account banao (agar nahi hai).
2. **New repository** banao. Naam: `smarthome-app`. Public ya Private, dono chalega.
3. Is zip ki **saari files aur folders** repository mein upload karo (Add file -> Upload files). `.github` folder bhi jaana chahiye. Agar `.github` folder drag-drop mein nahi dikhe, to repository mein "Create new file" se `.github/workflows/build-apk.yml` naam daalo aur us file ka text paste karo.
4. Repository ke **Actions** tab par jao. "Build APK" workflow ko **Run workflow** dabao. (Upload ke baad apne aap bhi chalta hai.)
5. 5 se 10 minute baad workflow ke andar **Artifacts** mein **SmartHome-APK** milega. Download karo, zip kholo, andar `app-debug.apk` hai.
6. APK phone mein bhejo aur install karo. Android "unknown source" allow karne ko kahega.

Agar build red (fail) ho jaye, to us step ka error text mujhe bhej do. Main theek kar dunga.

## ESP32 se local control (bina internet)
1. Phone ko Wi-Fi **ESP32_SmartHome** (password `12345678`) se jodo.
2. **Mobile data band karo.** Warna Android local requests ko data par bhej deta hai aur board nahi milta.
3. App mein gear -> Settings -> **Use real device** on, address `192.168.4.1`, **Test connection**.

## Internet se control
Settings mein Connection type = Internet. Iske liye app ko pehli baar internet chahiye (MQTT library jsDelivr se aati hai).

## Dhyan
- Ye **debug** APK hai. Play Store par daalne ke liye signed release build aur Google developer account chahiye.
- Asli ESP32 par abhi test nahi hua. Pehle chhote LED se try karo.
