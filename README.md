# DS4Windows 3.5 Calendar Fix

نسخة غير رسمية من فرع DS4Windows 3.5 مع إصلاح حفظ التاريخ عند استخدام تقويم أم القرى أو التقويم الفارسي. لا تغيّر لغة ويندوز أو إعدادات المنطقة. تتضمن بيئة .NET اللازمة لتشغيل التطبيق على Windows x64.

## التثبيت

1. نزّل `DS4Windows-3.5-Calendar-Setup.exe` وشغّله.
2. افتح DS4Windows من اختصار سطح المكتب أو قائمة Start.
3. اختر نوع يد التحكم في شاشة التشغيل الأول. ثبّت ViGEmBus إذا طلبه البرنامج، ثم أعد تشغيل ويندوز إذا طلب المثبّت ذلك.

أغلق النسخة القديمة قبل التثبيت. المثبّت لا يحذف ملفات إعدادات المستخدم. إذا كنت قد غيّرت تنسيق المنطقة لتشغيل النسخة القديمة، يمكنك إعادته إلى ما كان عليه.

## English

This unofficial build is based on the DS4Windows 3.5 fork. It fixes the settings date serialization crash with non-Gregorian calendars and leaves Windows language and region settings unchanged. The x64 installer includes the .NET runtime. ViGEmBus may still need to be installed when prompted. HidHide and FakerInput are optional.

## Source and license

DS4Windows is licensed under GPL-3.0. The complete corresponding source, the calendar change and packaging scripts are in `DS4Windows-3.5-Calendar-Source.zip`. The upstream source is [ds4windowsapp/DS4Windows](https://github.com/ds4windowsapp/DS4Windows/tree/43c4aed36110f0f81d9f61c772804aecf0a54f68). License and notices are included in the source and installed application.

To rebuild, extract the source archive, install the .NET 8 SDK, and run `packaging/build.ps1` in PowerShell on Windows. The script creates an `artifacts` directory. See `SHA256SUMS.txt` for file hashes.
