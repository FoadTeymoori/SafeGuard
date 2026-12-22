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

ا🟡SafeGuard پروژه‌ای است که با هدف تشخیص برخی از خطرات محیطی مانند زلزله، آتش‌سوزی و نشت گاز طراحی شده است.

ایده اصلی این پروژه، ترکیب چند حسگر مختلف در یک سامانه واحد برای پایش شرایط محیط و شناسایی نشانه‌های خطر است. در این پروژه تلاش شده است با استفاده از سخت‌افزار و برنامه‌نویسی، سیستمی طراحی شود که شرایط محیطی را بررسی کرده و در صورت شناسایی وضعیت غیرعادی هشدار دهد.

> هدف من از ساخت SafeGuard، کسب تجربه عملی در زمینه الکترونیک، برنامه‌نویسی میکروکنترلرها است.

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

### 📷 نمونه فیزیکی SafeGuard

<p align="center">
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c5897427-6066-46a4-96fd-bbe516e9ef6a" />
</p>


---

## 🧠 نحوه عملکرد

ا🟡SafeGuard با استفاده از حسگرهای مختلف، اطلاعات محیط را دریافت می‌کند. این اطلاعات توسط واحد پردازش بررسی می‌شوند تا نشانه‌های احتمالی خطر شناسایی شوند. در صورت شناسایی نشانه‌های خطر، سیستم می‌تواند هشدار مربوطه را فعال کند.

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


## ⚠️ نکات ایمنی

ا⚠️SafeGuard یک پروژه آموزشی و آزمایشی است. عملکرد آن به نوع حسگرها، شرایط محیطی، کالیبراسیون و طراحی سیستم بستگی دارد و ممکن است همه خطرات را به‌درستی تشخیص ندهد.

این پروژه به‌عنوان یک سامانه ایمنی تأییدشده در نظر گرفته نشده و جایگزین تجهیزات استاندارد تشخیص آتش، گاز یا زلزله نیست. برای حفاظت از جان و اموال، همیشه از تجهیزات ایمنی معتبر و تأییدشده استفاده کنید.

---
## 🔌 اتصالات سخت‌افزاری (Hardware & Wiring)

در این پروژه از سنسورهای تشخیص آتش، گاز و لرزش برای شناسایی شرایط خطرناک استفاده شده است. وضعیت هشدار نیز با استفاده از LED، بازر و نمایشگر OLED به کاربر اطلاع داده می‌شود.

### 📌 Pin Configuration

| قطعه | پایه قطعه | پایه آردوینو |
|---|---|---|
| LED سبز | Anode (+) | D3 |
| LED زرد | Anode (+) | D2 |
| LED قرمز | Anode (+) | D4 |
| Buzzer | Signal (+) | D14 |
| لامپ | Signal | D16 |
| سنسور گاز | DO | D17 |
| سنسور تشخیص آتش | DO | D18 |
| سنسور لرزش / زلزله | DO | D19 |
| OLED | SDA | SDA |
| OLED | SCL | SCL |
| OLED | VCC | مطابق مشخصات ماژول |
| OLED | GND | GND |

<br><br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:100000,50:8B0000,100:FF3030&height=120&section=footer" width="100%" alt="Footer">

</div>
