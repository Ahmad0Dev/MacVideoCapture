# MacVideoCapture

**macOS HDMI Capture & Live Preview | عرض مصادر الفيديو الخارجية على macOS**

![MacVideoCapture — Architecture Diagram](docs/architecture.svg)

## Architecture | البنية البرمجية

يعرض المخطط أعلاه المسار الفعلي في المشروع: **مصدر فيديو HDMI** (مثل Mac mini أو جهاز ألعاب) → **جهاز التقاط فيديو خارجي** → **AVCaptureDevice** → **CaptureManager / AVCaptureSession** → **VideoPreviewView** على MacBook.

**المكونات الأساسية:**
- `App.swift` و`ContentView.swift`: واجهة SwiftUI وإظهار المعاينة ولوحات التحكم.
- `CaptureManager.swift`: اكتشاف أجهزة الالتقاط واختيار المصدر وإدارة الجلسة وضبط الدقة ومعدل الإطارات.
- `VideoPreviewView.swift`: عرض جلسة الفيديو المباشر.
- `DevicePanel.swift` و`SettingsPanel.swift`: اختيار الجهاز وإعدادات الوضع التلقائي واليدوي.
- `ControlButtons.swift` و`HelpPanel.swift` و`Language.swift`: عناصر الواجهة والمساعدة واللغة.

**Data path:** HDMI source → compatible capture hardware → macOS video device → AVFoundation capture session → app preview.

**Scope:** The source implements live preview for external capture devices recognized by macOS. Available resolution and frame rate depend on the connected device and format support. The diagram is architectural documentation, not a claim that every HDMI device or listed frame rate has been independently tested.

---


<div dir="rtl">

## عربي
تم تطوير التطبيق لغرض عرض شاشة جهاز الماك ميني على شاشة الماك بوك عبر جهاز التقاط الفيديو، مع إمكانية التحكم في الجودة والتردد بشكل يدوي أو تلقائي.
كما يمكن أيضًا عرض شاشات عدة أجهزة مثل PS5 وXbox.

### المميزات
- عرض فيديو مباشر من أي جهاز التقاط HDMI
- التحكم في جودة الفيديو يدوياً أو تلقائياً
- واجهة مستخدم بسيطة وسهلة الاستخدام
- دعم اللغتين العربية والإنجليزية
- اختصارات لوحة المفاتيح للتحكم السريع

### متطلبات النظام
- macOS 12.0 أو أحدث
- جهاز التقاط فيديو متوافق مع macOS


### التثبيت
1. قم بتحميل أحدث إصدار من هنا : https://t.me/A7maad_dev/16456
2. افتح ملف DMG وقم بسحب التطبيق إلى مجلد Applications
3. افتح التطبيق من مجلد Applications

</div>

## English

The application was developed to display the Mac Mini screen on the MacBook via a video capture device, with the ability to control quality and frequency manually or automatically.
It can also display the screens of multiple devices, such as the PS5 and Xbox.

### Features
- Live video display from any HDMI capture device
- Manual or automatic video quality control
- Simple and easy-to-use interface
- Arabic and English language support
- Keyboard shortcuts for quick control

### System Requirements
- macOS 12.0 or later
- Video capture device compatible with macOS

### Installation
1. Download the latest version from here : https://t.me/A7maad_dev/16456
2. Open the DMG file and drag the app to Applications folder
3. Open the app from Applications folder

## Developer
By AhmadDev ([@T8ne_](https://twitter.com/T8ne_))

## License
© 2024 AhmadDev. All rights reserved.
