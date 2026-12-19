আমার ভূমি ক্যালকুলেটর — Android Studio Project
=============================================

এই প্রজেক্টে ওয়েব ক্যালকুলেটরটি Android WebView-এর মধ্যে রাখা হয়েছে।
অ্যাপটি চালাতে ইন্টারনেট প্রয়োজন হবে না। হিসাবের স্থানীয় ইতিহাস ফোনের
অ্যাপ-স্টোরেজে থাকবে।

APK তৈরির নিয়ম
--------------
১. কম্পিউটারে Android Studio ইনস্টল করুন।
২. Android Studio খুলে "Open" নির্বাচন করুন।
৩. এই ZIP ফাইল Extract করে পাওয়া AmarBhumiCalculator/ ফোল্ডারটি খুলুন।
৪. Gradle Sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন। প্রয়োজন হলে Android Studio-কে
   Android SDK Platform 35 এবং Android Build Tools ইনস্টল করতে দিন।
৫. মেনু থেকে Build > Build Bundle(s) / APK(s) > Build APK(s) চাপুন।
৬. APK তৈরি হলে Android Studio-তে "Locate" চাপুন।

সাধারণত APK পাওয়া যাবে:
app/build/outputs/apk/debug/app-debug.apk

ফোনে ইনস্টল
------------
APK ফোনে কপি করে খুলুন। ফোনে অনুমতি চাইলে "Install unknown apps" অনুমতি দিন।
এটি debug APK; Play Store-এ প্রকাশের জন্য signed release build প্রয়োজন।

প্রযুক্তিগত তথ্য
---------------
Application ID: com.amarbhumi.calculator
Version: 1.0
Minimum Android: Android 6.0 (API 23)
Target SDK: 35

নোট
----
এই অ্যাপটি আগের ওয়েব ক্যালকুলেটরের একই হিসাব ও ফিচার ব্যবহার করে।
স্থানীয় জমির একক/রূপান্তরের প্রচলন এলাকাভেদে ভিন্ন হতে পারে; প্রয়োজনমতো
স্থানীয় ভূমি অফিসের তথ্যের সঙ্গে যাচাই করুন।
