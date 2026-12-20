Technical Notes
Docker Challenge
أكبر مشكلة واجهتني كانت أن Docker لم يكن يعمل في البداية، لذلك لم أستطع بناء الصورة. بعد تشغيل Docker Desktop والتأكد من عمل Docker Engine بشكل صحيح، تمكنت من بناء الصورة وتشغيل الحاوية بنجاح.
GitHub Lesson
تعلمت كيفية استخدام GitHub لإدارة المشروع ورفع التعديلات بشكل منظم، بالإضافة إلى إنشاء Pull Request ودمجه مع الفرع الرئيسي.
وهذه كلها اشياء مفيدة جدا للحساة العمليةوالشغل مع تيم ومع شركات 
Assignment 3 Deployment Note

بالنسبة للواجب 3، المدرس كان ناصحنا نستخدم ClawCloud (run.claw.cloud)، بس اكتشفت إنها سكّرت نهائياً، فجرّبت النشر أول إشي على iximiuz Docker playground مؤقت (git 2.43.0، Docker Engine 29.10.1، clone SHA bab3b8ca308c4b24fc6f383d2bcc975ad8f371db، عملت build واشتغلت الحاوية تمام على 127.0.0.1:8080->80، و/health.html رجّع 200 OK). وبعدين نشرت النسخة الأساسية على Render Free Docker web service على https://studybuddy-rw3q.onrender.com/ وحطيت PORT=80 لأنه nginx بيشتغل على 80 بينما Render افتراضياً بيستخدم 10000. النسخة المجانية بتنام بعد 15 دقيقة بدون استخدام وبتصحى مع أول طلب.
