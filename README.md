
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:100000,50:8B0000,100:FF3030&height=200&section=header&text=SafeGuard&fontSize=70&fontColor=FFFFFF&fontAlignY=40&animation=fadeIn&desc=Detect.%20Alert.%20Protect.&descSize=22&descAlignY=75" width="100%" alt="SafeGuard Header">

<img src="https://readme-typing-svg.herokuapp.com/?font=Fira+Code&size=22&duration=3000&pause=1000&color=FF4444&center=true&vCenter=true&width=750&lines=Multi-Hazard+Detection+System;Earthquake+%7C+Fire+%7C+Gas;An+Engineering+Project" alt="Typing SVG">

<br>

<img src="https://img.shields.io/badge/Project-SafeGuard-red?style=for-the-badge&logo=github" alt="SafeGuard">
<img src="https://img.shields.io/badge/Category-Electronics-212121?style=for-the-badge&logo=arduino" alt="Electronics">
<img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" alt="Development Status">

</div>

---

## 📌 درباره پروژه

SafeGuard پروژه‌ای است که با هدف تشخیص برخی از خطرات محیطی مانند زلزله، آتش‌سوزی و نشت گاز طراحی و ساخته شده است.

ایده اصلی این پروژه، ترکیب چند حسگر مختلف در یک سامانه واحد برای پایش شرایط محیط و شناسایی نشانه‌های خطر است.

در این پروژه تلاش کردم با استفاده از سخت‌افزار و برنامه‌نویسی، سیستمی طراحی کنم که بتواند شرایط محیطی را بررسی کرده و در صورت شناسایی وضعیت غیرعادی، هشدار مناسب را فعال کند.

> هدف من از ساخت SafeGuard، تجربه عملی در زمینه الکترونیک، برنامه‌نویسی میکروکنترلرها و طراحی سامانه‌های تشخیص و هشدار است.

---

## ⚡ قابلیت‌ها

<table>
<tr>
<td align="center" width="33%">
<h3>🌎</h3>
<b>تشخیص لرزش</b>
<br>
<sub>بررسی لرزش‌های محیط</sub>
</td>

<td align="center" width="33%">
<h3>🔥</h3>
<b>تشخیص آتش</b>
<br>
<sub>شناسایی نشانه‌های آتش‌سوزی</sub>
</td>

<td align="center" width="33%">
<h3>💨</h3>
<b>تشخیص گاز</b>
<br>
<sub>پایش گازهای قابل تشخیص</sub>
</td>
</tr>
</table>

| قابلیت | توضیحات |
|---|---|
| 🌎 تشخیص لرزش | بررسی لرزش‌های محیط با استفاده از حسگر مربوطه |
| 🔥 تشخیص آتش | شناسایی نشانه‌های مرتبط با آتش‌سوزی |
| 💨 تشخیص گاز | پایش گازهای قابل تشخیص توسط حسگر |
| 🚨 سیستم هشدار | اطلاع‌رسانی در صورت شناسایی شرایط غیرعادی |
| 🔗 سیستم یکپارچه | ترکیب چند قابلیت تشخیص در یک سامانه واحد |

---

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" alt="Divider">
</p>

## 🎬 نمایش پروژه

<div align="center">

### 📷 نمونه فیزیکی SafeGuard

<img width="95%" alt="نمونه فیزیکی پروژه SafeGuard" src="https://github.com/user-attachments/assets/2cbc99f7-b476-4068-a2bf-30889b3b976f">

<br><br>

### ⚙️ نمایش عملکرد

<img src="assets/demo.gif" alt="SafeGuard Demo" width="85%">

</div>

> تصویر بالا نمونه فیزیکی پروژه SafeGuard را نشان می‌دهد. GIF عملکرد سیستم نیز در این بخش قرار خواهد گرفت.

---

## 🧠 نحوه عملکرد

SafeGuard با استفاده از حسگرهای مختلف، اطلاعات محیط را دریافت می‌کند. این اطلاعات توسط واحد پردازش بررسی شده و بر اساس شرایط تعریف‌شده، وضعیت محیط ارزیابی می‌شود.

در صورت شناسایی نشانه‌های خطر، سیستم می‌تواند هشدار مربوطه را فعال کند.

```mermaid
flowchart TD
    A["🌎 پایش محیط"] --> B["📡 دریافت اطلاعات حسگرها"]
    B --> C["🧠 پردازش اطلاعات"]
    C --> D{"⚠️ شرایط غیرعادی؟"}
    D -->|بله| E["🚨 فعال‌سازی هشدار"]
    D -->|خیر| F["🔄 ادامه پایش"]
    F --> A
```

---

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" alt="Divider">
</p>

## 🛠️ سخت‌افزار مورد استفاده

<p align="center">
  <img src="https://skillicons.dev/icons?i=arduino,cpp&perline=4" alt="Arduino and C++">
</p>

> فهرست زیر با تکمیل پروژه و مشخص شدن قطعات نهایی به‌روزرسانی خواهد شد.

- میکروکنترلر
- حسگر تشخیص لرزش
- حسگر تشخیص آتش
- حسگر تشخیص گاز
- ماژول هشدار

---

## 📂 ساختار پروژه

```text
SafeGuard/
├── README.md
├── src/
│   └── main.ino
├── assets/
│   ├── demo.gif
│   ├── mascot.png
│   └── images/
│       ├── project.jpg
│       └── circuit.jpg
└── docs/
    └── documentation.md
```

---

## 🚧 برنامه توسعه

- [x] ایده‌پردازی و تعریف هدف پروژه
- [x] شروع طراحی و پیاده‌سازی
- [ ] تکمیل بخش تشخیص زلزله
- [ ] تکمیل بخش تشخیص آتش
- [ ] تکمیل بخش تشخیص گاز
- [ ] یکپارچه‌سازی بخش‌های مختلف
- [ ] آزمایش و بررسی عملکرد
- [ ] تهیه مستندات نهایی

---

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" alt="Divider">
</p>

## ⚠️ نکات ایمنی

SafeGuard یک پروژه آموزشی و آزمایشی است و عملکرد آن به نوع حسگرها، شرایط محیطی، کالیبراسیون و طراحی سیستم بستگی دارد.

این پروژه به‌عنوان یک سامانه ایمنی تأییدشده در نظر گرفته نشده و جایگزین تجهیزات استاندارد تشخیص آتش، گاز یا سامانه‌های تخصصی پایش زلزله نیست.

---

## 👨‍💻 سازنده

این پروژه حاصل علاقه من به الکترونیک، برنامه‌نویسی و ساخت سامانه‌های کاربردی است.

امیدوارم SafeGuard در مسیر توسعه به پروژه‌ای کامل‌تر تبدیل شود و تجربه‌های بیشتری در زمینه طراحی و پیاده‌سازی سیستم‌های سخت‌افزاری و نرم‌افزاری به من بدهد.

<br>

<div align="center">

<img src="assets/mascot.png" width="150" alt="SafeGuard Mascot">

<br>

### SafeGuard

<sub>Detect. Alert. Protect.</sub>

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:100000,50:8B0000,100:FF3030&height=120&section=footer" width="100%" alt="Footer">

</div>
