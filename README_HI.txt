INDIA INSTAGRAM - Flutter starter source

यह Android और Web दोनों के लिए एक ही Flutter project है।

पहले जरूरी:
1. Flutter SDK और Android Studio कंप्यूटर पर इंस्टॉल करें।
2. Firebase Console में नया project बनाएं: India Instagram.
3. Firebase में Android app जोड़ें (package name: com.india.instagram).
4. Firebase में Web app भी जोड़ें।
5. Authentication > Sign-in method में Email/Password चालू करें।
6. Firestore Database और Storage बनाएं।
7. प्रोजेक्ट की root folder में FlutterFire CLI चलाएं:
   dart pub global activate flutterfire_cli
   flutterfire configure
   इससे lib/firebase_options.dart बनेगा। यह फाइल इस starter में नहीं है क्योंकि Firebase project की अपनी keys चाहिए।
8. Firebase Console में firestore.rules और storage.rules की सामग्री संबंधित Rules टैब में publish करें।
9. चलाने के लिए:
   flutter pub get
   flutter run
10. Website:
   flutter build web
11. Android APK:
   flutter build apk --release

ध्यान दें:
- यह शुरुआती working foundation है: Email login/register, feed, photo/video upload, likes, basic reels, profile.
- Chat, comments, follow system, notifications और production-grade moderation अभी शामिल नहीं हैं।
- Firestore rules starter rules हैं; public launch से पहले इन्हें review और test करें।
- APK बनाने के लिए Flutter/Android build environment चाहिए; यह ZIP खुद APK नहीं है।
