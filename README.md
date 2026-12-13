# Lexora – Words & Phrases

**Lexora** is a lightweight English-learning web app for Arabic-speaking learners. It helps users collect English vocabulary, phrases, and sentences, review what they have learned, and build a consistent daily learning habit.

> **Tagline:** Words. Phrases. Fluency.

## Features

- **Personal vocabulary library:** Save English words, phrases, and sentences with their Arabic meanings, then organize and revisit them.
- **Review mode:** Practice saved entries using a flashcard-style review experience.
- **Quizzes:** Test your knowledge with either multiple-choice questions or a typing mode where you enter the answer yourself and check it.
- **Daily goal and streak:** Set a daily learning target, track progress for the day, and see your consecutive-day streak.
- **Book reader:** Open supported books in the built-in reader, listen to text with speech playback, and select words to explore their meaning.
- **Highlights and notes:** Highlight sentences in the reader using different colors and save an optional note with each highlight.
- **Sentence saving:** Keep useful sentences in your learning library for later review.
- **Export and backup:** Export learning entries as a CSV file that can be opened in Excel, use the print dialog to save a PDF, and create or restore a JSON backup.
- **Installable PWA:** The app includes a web app manifest, app icons, and a service worker so it can be installed from a supported mobile browser and its app shell can be cached for offline use.

## Run locally

Because the app uses browser features such as a service worker, run it from a local web server rather than opening `index.html` directly as a file.

For example, if Python is installed:

```bash
cd Lexora-PWA
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Service workers generally require HTTPS in production (or localhost during local development).

## Publish with GitHub Pages

1. Create a GitHub repository named `Lexora` (or another name you prefer).
2. Upload the contents of this folder to the repository's publishing branch (commonly `main`). Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the icon files together at the published site root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site. The public URL will be shown in the Pages settings.

## Install on a phone

- **Android:** Open the published HTTPS site in Chrome, open the browser menu, and choose **Install app** or **Add to Home screen** when offered.
- **iPhone/iPad:** Open the published HTTPS site in Safari, tap **Share**, then **Add to Home Screen**.

## Translation

Meanings and translations use the free MyMemory API (`api.mymemory.translated.net`), so they need an internet connection and have a daily free quota. If the quota is reached, type the meaning yourself and the app still saves it. Inside Claude artifacts it uses Claude instead.

## Data and privacy notes

- Learning data is stored in the browser on the device. It is not automatically synchronized between a computer and a phone.
- Use the app's backup export and restore options to move a backup between devices where supported.
- The service worker can cache the app shell, but this does not by itself synchronize user data or guarantee that every reader feature works offline.
- Keep personal backups somewhere safe. Clearing browser site data may remove locally stored learning data.

## Project structure

```text
Lexora-PWA/
├── index.html              # Main application
├── manifest.webmanifest    # Installable web app metadata
├── sw.js                   # Service worker for app-shell caching
├── icon-192.png            # App icon
├── icon-512.png            # App icon
├── icon-maskable-512.png   # Android adaptive icon
├── apple-touch-icon.png    # iPhone/iPad home-screen icon
└── README.md               # Project overview and publishing guide
```

## Technology

Lexora is delivered as a browser-based HTML application with browser storage, a web app manifest, and a service worker. No account or backend synchronization service is configured in this package.

---

## بالعربية

**Lexora** تطبيق بسيط لتعلّم الإنجليزية، يساعد المتعلم العربي على حفظ الكلمات والعبارات والجمل الإنجليزية مع معانيها بالعربية، ومراجعتها باستمرار.

### أبرز المميزات

- حفظ الكلمات والعبارات والجمل مع ترجمتها.
- مراجعة المحتوى باستخدام البطاقات التعليمية.
- اختبار اختيار من متعدد أو اختبار كتابة تكتب فيه الإجابة بنفسك.
- تحديد هدف يومي ومتابعة الإنجاز وسلسلة الأيام المتواصلة.
- قارئ كتب مدمج مع إمكانية الاستماع إلى النص وتحديد الكلمات.
- تظليل الجمل داخل القارئ بألوان مختلفة وإضافة ملاحظات.
- تصدير البيانات بصيغة CSV المتوافقة مع Excel، والطباعة أو الحفظ بصيغة PDF.
- إنشاء نسخة احتياطية بصيغة JSON واستعادتها.
- إمكانية تثبيت التطبيق على الهاتف من المتصفح، مع تخزين ملفات التطبيق الأساسية مؤقتاً للاستخدام دون اتصال.

### ملاحظات مهمة

- تُحفظ بيانات التعلّم في المتصفح وعلى الجهاز نفسه، ولا تتم مزامنتها تلقائياً بين الهاتف والكمبيوتر.
- لنشر التطبيق مجاناً، يمكن رفع محتويات المجلد إلى مستودع GitHub وتفعيل GitHub Pages من إعدادات المستودع.
- بعد النشر عبر HTTPS، افتحي الرابط من متصفح الهاتف واختاري **Add to Home Screen** أو **Install app** إذا كان الخيار متاحاً.
