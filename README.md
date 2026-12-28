# MugenAndroid & MugenCharMaker

## 1. تطبيق اللعبة: MugenAndroid (`arm64-v8a`, Android 14)
**[اضغط هنا لتنزيل MugenAndroid-debug.apk (56.54 MB)](https://github.com/lgxmanzerox/my-project/raw/main/MugenAndroid-debug.apk)**

- نواة **Ikemen GO v1.0+** (دعم WinMUGEN / 1.0 / 1.1 و`SFFv1/v2` وOpenGL ES 3.2 / Vulkan وGGPO Rollback)
- الـ Screenpack الأساسي مدمج (**214 ملفاً** نظيفاً في `manifest.txt`)
- محرر تخصيص أزرار اللمس بالسحب والإفلات (`TouchEditorActivity`) مع D-Pad صليب واضح و3 أنماط للأسهم
- مستورد شخصيات/مراحل (`ZIP`) وموسيقى عبر **SAF** مع تحديث `data/select.def` تلقائياً
- غرفة **Hotspot / LAN** مع كشف IP نقطة الاتصال، بث UDP على الشبكة الفرعية، فحص `SHA-256`، وحفظ IP المضيف تلقائياً في `save/config.ini`

## 2. صانع الشخصيات: MugenCharMaker (Android 14)
**[اضغط هنا لتنزيل MugenCharMaker-debug.apk (27 KB)](https://github.com/lgxmanzerox/my-project/raw/main/MugenCharMaker-debug.apk)**

- إنشاء شخصيات MUGEN من صور **PNG شفافة** مباشرة من الجوال
- كاتب **`SFFv2 PNG32`** حقيقي مطابق لقارئ **Ikemen GO** (ألوان كاملة 32-bit وشفافية)
- محرر **لمس** لرسم **Hurtbox (`Clsn2` أزرق)** و**Hitbox (`Clsn1` أحمر)** وتحريك **نقطة الارتكاز (Axis)** + معاينة الحركة (`Play/Stop`)
- تصدير شخصية جاهزة بصيغة **`.zip`** (`.def`, `.sff`, `.air`, `.cmd`, `.cns`) للاستيراد مباشرة في **`MugenAndroid`**
