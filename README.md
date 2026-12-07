

## ESP32 se local control (bina internet)
1. Phone ko Wi-Fi **ESP32_SmartHome** (password `12345678`) se jodo.
2. **Mobile data band karo.** Warna Android local requests ko data par bhej deta hai aur board nahi milta.
3. App mein gear -> Settings -> **Use real device** on, address `192.168.4.1`, **Test connection**.

## Internet se control
Settings mein Connection type = Internet. Iske liye app ko pehli baar internet chahiye (MQTT library jsDelivr se aati hai).

## Dhyan
- Ye **debug** APK hai. Play Store par daalne ke liye signed release build aur Google developer account chahiye.
- Asli ESP32 par abhi test nahi hua. Pehle chhote LED se try karo.
