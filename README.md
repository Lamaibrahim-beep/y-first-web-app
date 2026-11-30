# Gesture Talk (التحدث بالإيماءات)

تطبيق ويب للتعرف على إيماءات اليد في الوقت الفعلي عبر المتصفح، ومدعوم بتقنية **MediaPipe Hands**. يستخدم التطبيق كاميرا الويب لتتبع نقاط اليد، وحساب عدد الأصابع الممدودة، وعرض الكلمات والرموز التعبيرية (الإيموجي) المقابلة لها مباشرة على الشاشة.

## المميزات

- **تتبع اليد في الوقت الفعلي:** يستخدم مكتبة `@mediapipe/hands` لاكتشاف 21 نقطة ثلاثية الأبعاد في اليد ورسم هيكل تخطيطي حي باللونين الأخضر والأحمر فوق بث الكاميرا.
- **التعرف على الإيماءات عبر عدّ الأصابع:** يقيّم مواقع مفاصل الأصابع (إحداثيات `y` لأطراف الأصابع مقارنة بالمفاصل الوسطى للسبابة والوسطى والبنصر والخنصر) لتصنيف وضعيات اليد وعرض العبارات الفورية:
  - **يد مفتوحة (4 أصابع أو أكثر ممدودة):** `🇬🇧 ENGLISH 🖐️`
  - **قبضة مغلقة (0 أصابع ممدودة):** `🧠 LANGUAGE ✊`
  - **يد مفتوحة جزئياً (من 1 إلى 3 أصابع ممدودة):** `🏅 OLYMPICS ✌️`
  - **عدم اكتشاف أي يد:** `👋 SHOW A HAND`
- **تشغيل مباشر بدون إعدادات معقدة:** يعمل التطبيق بالكامل داخل المتصفح باستخدام روابط CDN لمكتبات MediaPipe، دون الحاجة إلى خادم خلفي (Backend) أو تثبيت حزم إضافية.

## التقنيات المستخدمة

- **HTML5 و CSS3:** لبناء هيكل الصفحة، وتصميم الوضع الداكن (Dark Mode)، وعرض لوحة الرسم `<canvas>` بأبعاد (`640×480`).
- **JavaScript (ES6+):** لإدارة بث كاميرا الويب، وحساب إحداثيات نقاط اليد، وتحديث محتوى الصفحة ديناميكياً.
- **مكتبات MediaPipe (`v0.3` / `v0.4`):**
  - `@mediapipe/hands` — لاكتشاف نقاط اليد (`maxNumHands: 1`، `minDetectionConfidence: 0.5`).
  - `@mediapipe/camera_utils` — لالتقاط إطارات الفيديو من كاميرا الويب.
  - `@mediapipe/drawing_utils` — لرسم خطوط الهيكل والنقاط على اليد.

## البدء والتشغيل

### المتطلبات الأساسية
- متصفح ويب حديث (مثل Chrome أو Edge أو Firefox) مع تفعيل أذونات الوصول إلى الكاميرا.
- اتصال نشط بالإنترنت (لتحميل مكتبات MediaPipe من شبكة jsDelivr CDN).

### التشغيل محلياً
1. انسخ المستودع (Clone) إلى جهازك:
   ```bash
   git clone [https://github.com/Lamaibrahim-beep/y-first-web-app.git](https://github.com/Lamaibrahim-beep/y-first-web-app.git)
   cd y-first-web-app

# Gesture Talk

A real-time browser-based hand gesture recognition web application powered by **MediaPipe Hands**. Gesture Talk uses your webcam to track hand landmarks, count extended fingers, and display corresponding words and emojis on screen.

## Features

- **Real-Time Hand Tracking:** Uses `@mediapipe/hands` to detect 21 3D hand landmarks and draw a live green and red hand skeleton overlay on the video feed.
- **Finger-Count Gesture Recognition:** Evaluates finger joint positions (`y`-coordinates of tips vs. PIP joints for the index, middle, ring, and pinky fingers) to classify hand poses into instant visual prompts:
  - **Open Hand (4+ fingers extended):** `🇬🇧 ENGLISH 🖐️`
  - **Closed Fist (0 fingers extended):** `🧠 LANGUAGE ✊`
  - **Partial Hand (1–3 fingers extended):** `🏅 OLYMPICS ✌️`
  - **No Hand Detected:** `👋 SHOW A HAND`
- **Zero-Build Setup:** Runs entirely in the browser using CDN-hosted MediaPipe scripts—no backend server or package installation required.

## Tech Stack

- **HTML5 & CSS3:** Layout, dark-mode styling, and `<canvas>` rendering (`640×480`).
- **JavaScript (ES6+):** Webcam stream handling, landmark coordinate logic, and dynamic DOM updates.
- **MediaPipe (`v0.3` / `v0.4`):**
  - `@mediapipe/hands` — Hand landmark detection (`maxNumHands: 1`, `minDetectionConfidence: 0.5`).
  - `@mediapipe/camera_utils` — Webcam frame capture.
  - `@mediapipe/drawing_utils` — Hand skeleton connectors and landmark rendering.

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Edge, or Firefox) with webcam permissions enabled.
- An active internet connection (to load MediaPipe libraries from jsDelivr CDN).

### Running Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/Lamaibrahim-beep/y-first-web-app.git](https://github.com/Lamaibrahim-beep/y-first-web-app.git)
   cd y-first-web-app 
