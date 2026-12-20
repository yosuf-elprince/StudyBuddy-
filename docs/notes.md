Technical Notes
Docker Challenge
أكبر مشكلة واجهتني كانت أن Docker لم يكن يعمل في البداية، لذلك لم أستطع بناء الصورة. بعد تشغيل Docker Desktop والتأكد من عمل Docker Engine بشكل صحيح، تمكنت من بناء الصورة وتشغيل الحاوية بنجاح.
GitHub Lesson
تعلمت كيفية استخدام GitHub لإدارة المشروع ورفع التعديلات بشكل منظم، بالإضافة إلى إنشاء Pull Request ودمجه مع الفرع الرئيسي.
وهذه كلها اشياء مفيدة جدا للحساة العمليةوالشغل مع تيم ومع شركات 
Assignment 3 Deployment Note

The instructor-recommended ClawCloud (run.claw.cloud) had permanently shut down, so deployment was rehearsed in a temporary iximiuz Docker playground (git 2.43.0, Docker Engine 29.10.1, clone SHA bab3b8ca308c4b24fc6f383d2bcc975ad8f371db, build, container healthy on 127.0.0.1:8080->80, /health.html returned 200 OK) and production runs on a Render Free Docker web service at https://studybuddy-rw3q.onrender.com/ with PORT=80 because nginx listens on 80 while Render defaults to 10000; the free instance sleeps after 15 minutes idle and wakes on the first request.
