WATCH STORE — نظام إدارة المنتجات

الوظائف: تسجيل دخول المدير، إضافة المنتجات، تعديلها، حذفها، رفع صورها، تحديد السعر بالدينار العراقي والكمية. واجهة المتجر تقرأ المنتجات من قاعدة البيانات وتعرضها، والطلبات تُرسل إلى واتساب +9647846328937.

مهم: GitHub Pages لا يوفر قاعدة بيانات. هذه النسخة تستخدم Supabase Free كخدمة خلفية. لا تضع Service Role Key في ملفات الموقع أو تشاركها مع أحد.

الإعداد:
1. أنشئ مشروعاً مجانياً في https://supabase.com/
2. من Project Settings > API انسخ Project URL و anon/public key.
3. عدّل config.js وضع القيم مكان YOUR-PROJECT و YOUR_SUPABASE_ANON_PUBLIC_KEY.
4. افتح SQL Editor في Supabase، والصق setup.sql بعد استبدال admin@example.com ببريد المدير الحقيقي في كل المواضع، ثم Run.
5. من Authentication > Users أنشئ مستخدم المدير بنفس البريد وكلمة مرور قوية.
6. ارفع index.html و admin.html و config.js إلى جذر مستودع WATCH-STORE واستبدل index.html القديم، ثم Commit changes.
7. بعد النشر افتح https://USERNAME.github.io/WATCH-STORE/admin.html وسجل الدخول.
8. أضف المنتجات وصورها. ستظهر تلقائياً في واجهة المتجر.

لا تنشر setup.sql أو كلمات المرور في الموقع. احتفظ بنسخة منه عندك.
ملاحظة: هذه نسخة أولية؛ لا تخصم المخزون تلقائياً ولا تحفظ الطلبات في قاعدة البيانات، بل ترسل الطلب إلى واتساب لتأكيده يدوياً.
