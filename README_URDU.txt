VoiceCity 3D — Android Project

یہ Android Studio project ہے۔ اس فولڈر سے APK بنانے کے لیے:

1) کمپیوٹر پر Android Studio انسٹال کریں۔
2) Android Studio میں اس فولڈر VoiceCity3D کو Open کریں۔
3) Gradle Sync مکمل ہونے دیں (انٹرنیٹ درکار ہے)۔
4) Build > Build Bundle(s) / APK(s) > Build APK(s) منتخب کریں۔
5) APK عام طور پر app/build/outputs/apk/debug/app-debug.apk میں بنے گی۔
6) APK اپنے Android فون میں منتقل کرکے انسٹال کریں۔

اہم:
- گیم کے 3D گرافکس کے لیے انٹرنیٹ درکار ہے کیونکہ Three.js CDN سے لوڈ ہوتی ہے۔
- پہلی بار Voice استعمال کرنے پر Microphone permission Allow کریں۔
- اردو Voice recognition کی دستیابی فون کے Speech Services اور انٹرنیٹ پر منحصر ہے۔
- یہ project source package ہے؛ اس ماحول میں Android SDK/Gradle موجود نہ ہونے کی وجہ سے تیار APK compile نہیں کی گئی۔

صرف Android موبائل سے APK بنانے کا آسان طریقہ (GitHub Actions):
1) GitHub پر اکاؤنٹ بنائیں/لاگ اِن کریں اور New repository بنائیں۔ نام VoiceCity3D رکھیں۔
2) ZIP فائل extract کریں۔ اس کے اندر VoiceCity3D_Android فولڈر کے تمام فولڈرز/فائلیں نئی repository میں upload کریں۔
3) Upload مکمل ہونے کے بعد Actions ٹیب کھولیں۔ پہلی بار workflow چلانے کے لیے Build VoiceCity3D APK منتخب کریں اور Run workflow دبائیں۔
4) Build مکمل ہونے پر اسی run کو کھولیں۔ نیچے Artifacts میں VoiceCity3D-debug-APK پر دبائیں؛ ZIP ڈاؤن لوڈ ہوگی۔
5) ڈاؤن لوڈ ZIP کو Files ایپ میں extract کریں۔ app-debug.apk کھولیں اور Install کریں۔ اگر اجازت مانگے تو Settings میں اس فائل مینیجر کے لیے Install unknown apps کی اجازت دیں۔
نوٹ: یہ debug/test APK ہے، Play Store کی release signing نہیں۔ گیم میں Three.js CDN سے آتا ہے، اس لیے کھیلتے وقت انٹرنیٹ درکار ہوگا۔
