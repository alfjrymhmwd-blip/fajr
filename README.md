# رجال الفجر

تحدي صلاة الفجر بين الأصدقاء. موقع من صفحة واحدة (`index.html`) يعمل على أي متصفح.

## ربط قاعدة البيانات (مرة واحدة، مجاناً)

بدون هذه الخطوة يعمل الموقع، لكن التسجيل يبقى على جهاز كل شخص ولا تعمل المجموعات المشتركة.

1. افتح https://console.firebase.google.com وسجّل الدخول بحساب Google.
2. اضغط **Add project** (إنشاء مشروع)، وسمّه مثلاً `rijal-alfajr`. يمكنك إيقاف Google Analytics.
3. من القائمة: **Build ← Authentication ← Get started**، ثم فعّل **Anonymous** (مجهول).
4. من القائمة: **Build ← Firestore Database ← Create database**. اختر أقرب موقع لك، وابدأ بـ **production mode**.
5. في Firestore افتح تبويب **Rules**، والصق محتوى ملف `firestore.rules`، ثم اضغط **Publish**.
6. من **Project settings** (رمز الترس) ← **Your apps** ← اضغط رمز الويب `</>`، وسجّل تطبيقاً. ستظهر لك بيانات `firebaseConfig`.
7. في `index.html` استبدل السطر:
   ```js
   window.FIREBASE_CONFIG = null;
   ```
   بالبيانات التي ظهرت لك، مثل:
   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "...",
     authDomain: "rijal-alfajr.firebaseapp.com",
     projectId: "rijal-alfajr",
     appId: "..."
   };
   ```
   هذه البيانات ليست سرية؛ ما يحمي البيانات هو ملف القواعد.
8. في **Authentication ← Settings ← Authorized domains** أضف نطاق موقعك، مثل `username.github.io`.

## ملاحظات

- كل شخص يُعرَّف تلقائياً في متصفحه بدون كلمة مرور. لو مسح بيانات المتصفح أو غيّر الجوال يبدأ من جديد.
- أي شخص يستخدم الموقع يستطيع قراءة الأسماء والنقاط، ولا يستطيع تعديل إلا سجله.
- المواقيت تُحسب على الجهاز، وقد تختلف دقيقة أو دقيقتين عن تقويم المسجد.
