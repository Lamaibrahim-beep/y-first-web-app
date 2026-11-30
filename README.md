# Gesture Talk (التحدث بالإيماءات)

تطبيق ويب للتعرف على لغة الإشارة الأمريكية (**ASL**) وإيماءات اليد في الوقت الفعلي عبر المتصفح، ومدعوم بتقنية **MediaPipe Hands**. يتيح التطبيق للمستخدمين تحويل إشارات اليد الثابتة وتسلسلات الحركة إلى كلمات وعبارات فورية على الشاشة لتسهيل التواصل الشامل للجميع.

## الروابط المباشرة (Live Demo)

يمكنك تجربة التطبيق مباشرة عبر المتصفح من خلال GitHub Pages بدون أي تثبيت:
* **الوضع الأساسي (الإيماءات الثابتة):** [فتح index.html](https://lamaibrahim-beep.github.io/y-first-web-app/)
* **وضع الحركة وتسلسل لغة الإشارة (Motion & ASL Sequences):** [فتح motion.html](https://lamaibrahim-beep.github.io/y-first-web-app/motion.html)

## المميزات الرئيسية

- **تتبع اليد في الوقت الفعلي وعرض المرآة:** يستخدم مكتبة `@mediapipe/hands` لاكتشاف 21 نقطة ثلاثية الأبعاد في اليد ورسم هيكل تخطيطي حي باللونين الأخضر والأحمر، مع عكس الكاميرا أفقياً (`scaleX(-1)`) لتوفير تجربة مرآة طبيعية.
- **التعرف على إشارات ASL الأساسية:** يميز وضعية كل إصبع على حدة (بما في ذلك الإبهام) لعرض إشارات لغة الإشارة الفورية:
  - **يد مفتوحة (5 أصابع):** `🖐️ HELLO` (مرحباً)
  - **قبضة مغلقة (0 أصابع):** `✊ YES` (نعم)
  - **إشارة أحبك (الإبهام + السبابة + الخنصر):** `🤟 I LOVE YOU` (أحبك)
  - **علامة السلام (السبابة + الوسطى):** `✌️ PEACE` (سلام)
  - **علامة الموافقة (الوسطى + البنصر + الخنصر):** `👌 OK` (حسناً)
  - **إشارة الاتصال (الإبهام + الخنصر):** `🤙 CALL ME` (اتصل بي)
- **تتبع الحركة وتسلسل الجمل الكاملة (`motion.html`):** يدعم الربط بين إشارتين متتاليتين خلال 4 ثوانٍ، بالإضافة إلى اكتشاف حركة التمرير الأفقي لليد (Swipe)، مع تثبيت الجملة المكتملة على الشاشة لمدة 3 ثوانٍ:
  1. **فكرة (`IDEA` - الخنصر) $\leftarrow$ مدرسة (`SCHOOL` - كف مسطح):** `💡 I HAVE AN IDEA FOR OUR SCHOOL`
  2. **مدرسة (`SCHOOL`) $\leftarrow$ تواصل (`COMMUNICATE` - شكل حرف C):** `🏫 A SCHOOL WHERE EVERYONE CAN COMMUNICATE`
  3. **تواصل (`COMMUNICATE`) $\leftarrow$ الجميع (`EVERYONE` - الإبهام لأعلى):** `🤝 COMMUNICATION IS FOR EVERYONE`
  4. **واحد (`ONE` - السبابة) $\leftarrow$ تمرير اليد أفقياً (`SCAN`):** `✨ ONE SCAN, HANDS BECOME WORDS`

## هيكل المشروع

- `index.html` — النسخة الأساسية للتعرف على الإيماءات الثابتة وعرض العبارات الفورية.
- `motion.html` — النسخة المتقدمة لتتبع حركة المسح (Swipe) وربط تسلسلات لغة الإشارة الأمريكية (ASL Gloss).
- `README.md` — التوثيق باللغة الإنجليزية.
- `README.ar.md` — التوثيق باللغة العربية.

## التقنيات المستخدمة

- **HTML5 & CSS3:** تصميم واجهة داكنة متجاوبة مع شريط حالة تفاعلي لتتبع خطوات الإشارة، وعنصر `<canvas>` بأبعاد (`640×480`).
- **JavaScript (ES6+):** حساب إحداثيات المفاصل، واكتشاف الحركة الأفقية عبر سجل الإطارات، وإدارة ذاكرة التسلسل الزمني للإشارات.
- **MediaPipe (`v0.3` / `v0.4`):** `@mediapipe/hands` و `@mediapipe/camera_utils` و `@mediapipe/drawing_utils`.


# Gesture Talk

A real-time browser-based **American Sign Language (ASL)** and hand gesture recognition web application powered by **MediaPipe Hands**. Gesture Talk translates static handshapes and two-step motion sequences into instant on-screen words and phrases to make communication accessible for everyone.

## Live Demo

Try both versions directly in your browser via GitHub Pages—no installation required:
* **Standard Mode (Static Signs):** [Launch Gesture Talk (`index.html`)](https://lamaibrahim-beep.github.io/y-first-web-app/)
* **Motion & ASL Sequence Mode:** [Launch Motion Mode (`motion.html`)](https://lamaibrahim-beep.github.io/y-first-web-app/motion.html)

## Features

- **Real-Time Hand Tracking & Mirror View:** Uses `@mediapipe/hands` to detect 21 3D hand landmarks, renders a live green-and-red skeleton overlay, and mirrors the canvas (`scaleX(-1)`) for natural webcam interaction.
- **Individual Finger & Thumb Recognition:** Evaluates all five fingers independently to recognize core ASL signs:
  - **Open Hand (All 5 fingers):** `🖐️ HELLO`
  - **Closed Fist (0 fingers):** `✊ YES`
  - **Thumb + Index + Pinky:** `🤟 I LOVE YOU`
  - **Index + Middle:** `✌️ PEACE`
  - **Middle + Ring + Pinky:** `👌 OK`
  - **Thumb + Pinky:** `🤙 CALL ME`
- **Motion Swipe & 2-Step ASL Gloss Sequences (`motion.html`):** Tracks horizontal palm velocity to detect scanning motions and links consecutive ASL anchor signs within a 4-second window (locking completed sentences on screen for 3 seconds):
  1. **IDEA** (Pinky up) $\rightarrow$ **SCHOOL** (Flat B-hand): `💡 I HAVE AN IDEA FOR OUR SCHOOL`
  2. **SCHOOL** (Flat B-hand) $\rightarrow$ **COMMUNICATE** (C-hand): `🏫 A SCHOOL WHERE EVERYONE CAN COMMUNICATE`
  3. **COMMUNICATE** (C-hand) $\rightarrow$ **EVERYONE** (Thumb up): `🤝 COMMUNICATION IS FOR EVERYONE`
  4. **ONE** (Index up) $\rightarrow$ **SCAN** (Horizontal hand swipe): `✨ ONE SCAN, HANDS BECOME WORDS`

## Repository Structure

- `index.html` — Core static gesture recognition app.
- `motion.html` — Enhanced version supporting horizontal motion swipes and 2-step ASL sign sequences.
- `README.md` — Project documentation in English.
- `README.ar.md` — Project documentation in Arabic ([النسخة العربية](README.ar.md)).

## Tech Stack

- **HTML5 & CSS3:** Dark-mode UI, mirrored `<canvas>` rendering (`640×480`), and live sequence status bar.
- **JavaScript (ES6+):** Individual finger state detection, frame-history swipe velocity tracking, and timed ASL sequence state management.
- **MediaPipe (`v0.3` / `v0.4`):**
  - `@mediapipe/hands` — 21-point hand landmark detection (`maxNumHands: 1`, `minDetectionConfidence: 0.5`).
  - `@mediapipe/camera_utils` — Webcam frame capture.
  - `@mediapipe/drawing_utils` — Hand skeleton connectors and landmark rendering.

## Running Locally (Optional)

If you want to run or edit the project locally:
```bash
git clone [https://github.com/Lamaibrahim-beep/y-first-web-app.git](https://github.com/Lamaibrahim-beep/y-first-web-app.git)
cd y-first-web-app
python -m http.server 8000
