<div align="center">

<img src="techtrip-iptv.png" width="128" alt="TechTrip IPTV">

# TechTrip IPTV · رحلة تقنية

**مشغل IPTV سريع لسطح المكتب — Windows و Linux**<br>
**A fast IPTV player for the desktop — Windows & Linux**

[📝 المقال والشرح على مدونة رحلة تقنية · Read the article on Tech Trip](https://tech-trip-ar.blogspot.com/)

[⬇️ أحدث إصدار · Latest release](https://github.com/lord7oda/techtrip-iptv-releases/releases/latest)

</div>

---

## العربية

### التحميل
حمّل الملف المناسب لنظامك من صفحة **[أحدث إصدار](https://github.com/lord7oda/techtrip-iptv-releases/releases/latest)**:

| النظام | الملف | ملاحظة |
|---|---|---|
| ويندوز 10 / 11 (64-bit) | `TechTrip-IPTV-x.y.z-windows-x64-setup.exe` | مُثبّت — الخيار الموصى به |
| ويندوز (نسخة محمولة) | `TechTrip-IPTV-x.y.z-windows-x64-portable.zip` | فك الضغط وشغّل `techtrip_iptv.exe` |
| أي توزيعة لينكس | `TechTrip-IPTV-x.y.z-x86_64.AppImage` | لا يحتاج تثبيت، مدمج معه مشغل mpv |
| آرتش لينكس / EndeavourOS / Manjaro | `techtrip-iptv-x.y.z-1-x86_64.pkg.tar.zst` | `sudo pacman -U techtrip-iptv-*.pkg.tar.zst` |

**تشغيل AppImage:**
```bash
chmod +x TechTrip-IPTV-*-x86_64.AppImage
./TechTrip-IPTV-*-x86_64.AppImage
```
يعمل على التوزيعات الحديثة (Ubuntu 24.04 فأحدث، Fedora 40+، Debian 13، Arch…).

**ويندوز:** قد تظهر رسالة SmartScreen لأن البرنامج غير موقّع رقمياً — اضغط «مزيد من المعلومات» ثم «تشغيل على أي حال».

### المميزات
- قوائم Xtream Codes و M3U، أكثر من قائمة في نفس الوقت، مع دليل البرامج EPG
- بحث فوري في عشرات الآلاف من القنوات والأفلام والمسلسلات
- تشغيل بتسريع العتاد (4K / HEVC)، تسجيل البث، Multi-View حتى 9 شاشات، صورة داخل صورة
- شعارات القنوات تُجلب تلقائياً، وتفاصيل الأفلام من TMDB، وترجمات OpenSubtitles
- رقم سري للرقابة الأبوية، نسخ احتياطي مشفّر ومزامنة، وتحميل الأفلام للمشاهدة بدون إنترنت
- إضافة قنوات مجانية مفتوحة المصدر بضغطة واحدة

> البرنامج مشغّل فقط ولا يحتوي على أي قنوات أو اشتراكات. استخدم قوائم تملك حق مشاهدتها.

### التحقق من الملفات
كل إصدار يحتوي على `SHA256SUMS.txt`:
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## English

### Download
Grab the file for your system from the **[latest release](https://github.com/lord7oda/techtrip-iptv-releases/releases/latest)**:

| System | File | Notes |
|---|---|---|
| Windows 10 / 11 (64-bit) | `TechTrip-IPTV-x.y.z-windows-x64-setup.exe` | Installer — recommended |
| Windows (portable) | `TechTrip-IPTV-x.y.z-windows-x64-portable.zip` | Unzip and run `techtrip_iptv.exe` |
| Any Linux distribution | `TechTrip-IPTV-x.y.z-x86_64.AppImage` | No install, mpv bundled |
| Arch / EndeavourOS / Manjaro | `techtrip-iptv-x.y.z-1-x86_64.pkg.tar.zst` | `sudo pacman -U techtrip-iptv-*.pkg.tar.zst` |

**AppImage:** `chmod +x TechTrip-IPTV-*-x86_64.AppImage && ./TechTrip-IPTV-*-x86_64.AppImage`.
It runs on current distributions (glibc ≥ 2.39: Ubuntu 24.04+, Fedora 40+, Debian 13, Arch…).

**Windows:** SmartScreen may warn because the app isn't code-signed — choose *More info → Run anyway*.

### Features
- Xtream Codes & M3U playlists (several at once) with XMLTV EPG
- Instant search across tens of thousands of channels, movies and series
- Hardware-accelerated playback (4K / HEVC), recording, Multi-View up to 9, picture-in-picture
- Automatic channel logos, TMDB details, OpenSubtitles
- Parental PIN, encrypted backup & sync, offline downloads
- One-tap free open-source channel lists

> TechTrip IPTV is a player only; it ships no channels or subscriptions. Use playlists you are entitled to watch.

### Verify downloads
Every release includes `SHA256SUMS.txt`: `sha256sum -c SHA256SUMS.txt --ignore-missing`.

---

<div align="center">

Blog · المدونة: **[tech-trip-ar.blogspot.com](https://tech-trip-ar.blogspot.com/)**

</div>
