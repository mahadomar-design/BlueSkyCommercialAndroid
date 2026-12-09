BLUE SKY ENERGY COMMERCIAL – ANDROID WEBVIEW APP

URL: https://commercial.blueskyenergy.so/index.php
Package ID: so.blueskyenergy.commercial
Version: 1.0.0

WAXA APP-KU QABTO
- Website-ka Commercial-ka ayuu si toos ah ugu furaa Android WebView.
- JavaScript iyo DOM storage waa la taageeray si login/session-ka website-ku u shaqeeyo.
- GPS location permission: marka website-ku codsado, Android-ku wuxuu weydiinayaa oggolaanshaha location.
- File upload picker iyo downloads waa la taageeray.
- Back button wuxuu dib ugu noqonayaa boggii hore ee website-ka.
- Links-ka domain kale waxay ku furmayaan browser-ka telefoonka.

SIDA APK LOO DHISO
1. Ku rakib Android Studio (version cusub oo taageera Android Gradle Plugin 8.7.3).
2. Extract garee ZIP-kan.
3. Android Studio ka dooro File > Open, kadib dooro folder-ka BlueSkyCommercial.
4. Sug Gradle Sync inuu dhammaado.
5. Hubi in Android SDK Platform 35 la rakibay (SDK Manager).
6. Dooro Build > Build Bundle(s) / APK(s) > Build APK(s).
7. APK-ga waxaa laga helayaa app/build/outputs/apk/debug/app-debug.apk.
8. Ku rakib telefoonka Android-ka. Marka ugu horreysa, oggolow Location haddii website-ku u baahdo GPS.

MUHIIM
- Mashruucan waa Android Studio source project; APK horay loo compile-gareeyay kuma jiro.
- App-ku ma hagaajinayo 403 Forbidden ee hosting-ka. Haddii URL-ku browser-ka telefoonka ka bixiyo 403, app-kuna sidoo kale wuu heli karaa 403 ilaa cPanel/server permissions, .htaccess ama access rules la saxo.
- Website-ku waa inuu leeyahay HTTPS sax ah. App-ku ma daminayo SSL validation mana oggola mixed content.
- App-ku wuxuu adeegsanayaa login-ka iyo database-ka website-ka jira; ma kaydiyo passwords ama xog kale gudaha app-ka.
