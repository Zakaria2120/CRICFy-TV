CRICFy Firebase Android

إعدادات مؤكدة أدخلها المستخدم:
- Project ID: cfynewtv
- Storage bucket: cfynewtv.firebasestorage.app
- Realtime Database URL: https://cfynewtv-default-rtdb.firebaseio.com
- API key: القيمة التي أرسلها المستخدم
- App ID: 1:185914741153:android:49da167219b6ef69907be0
- Sender ID: 185914741153

تنبيه توافق:
قيمة App ID المرسلة هي Android App ID، بينما الواجهة تستخدم Firebase Web SDK داخل WebView.
لضمان اتصال Web SDK، يلزم أخذ إعدادات تطبيق Web من Firebase Console > Project settings > Your apps، خصوصاً Web appId.
إذا كانت قواعد Realtime Database تتطلب تسجيل دخول، يجب إعداد Firebase Authentication أيضاً.
المسارات الافتراضية في النموذج هي /matches و /channels وقد تحتاج تعديلها لتطابق هيكل قاعدة البيانات.

بناء APK:
1. ارفع محتويات المشروع إلى Repository على GitHub والفرع main.
2. افتح Actions > Build CRICFy APK > Run workflow.
3. نزّل Artifact باسم CRICFy-Firebase-debug، ثم استخرج app-debug.apk وثبته.

ملاحظة: المشروع قابل للبناء عبر GitHub Actions، لكن لا يمكن تأكيد عرض البيانات الفعلية قبل اختبار بنية قاعدة البيانات وقواعد الوصول.
لا تضع Service Account JSON أو private keys في التطبيق.
\nتمت إضافة رابط Realtime Database الذي زوده المستخدم: https://cfynewtv-default-rtdb.firebaseio.com (ينبغي تأكيده من Firebase Console).\n