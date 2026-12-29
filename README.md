Last updated: 2026-12-02

# مكتبة datetime للغة APL

كلمات عربية إضافية للغة APL (datetime).

## التثبيت

```
عمار مكتبة تحميل datetime
```

أو من داخل مشروعك:

```apl
استورد datetime
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `أيام` | `days` | ثابت |
| `ساعات` | `hours` | ثابت |
| `دقائق` | `minutes` | ثابت |
| `ثوان` | `seconds` | ثابت |
| `ميكروثاني` | `microseconds` | ثابت |
| `أسابيع` | `weeks` | ثابت |
| `التاريخ_اليوم` | `datetime.date.today` | دالة |
| `التاريخ_الآن` | `datetime.datetime.now` | دالة |
| `الوقت_عالمي_الآن` | `datetime.datetime.utcnow` | دالة |
| `حوّل_نص_لتاريخ` | `datetime.date.fromisoformat` | دالة |
| `التاريخ_من_رقم` | `datetime.date.fromordinal` | دالة |
| `رقم_السنة` | `year` | خاصية |
| `رقم_الشهر` | `month` | خاصية |
| `رقم_اليوم` | `day` | خاصية |
| `رقم_الساعة` | `hour` | خاصية |
| `رقم_الدقيقة` | `minute` | خاصية |
| `رقم_الثانية` | `second` | خاصية |
| `رقم_الميكروثانية` | `microsecond` | خاصية |
| `أيام_الفرق` | `days` | خاصية |
| `أيام_من_التاريخ` | `datetime.date.toordinal` | دالة |
| `التاريخ_إلى_نص` | `datetime.date.isoformat` | دالة |
| `حوّل_نص_لوقت` | `datetime.datetime.fromisoformat` | دالة |
| `فرق_الوقت` | `datetime.timedelta` | دالة |
| `فك_الوقت` | `datetime.datetime.strptime` | دالة |
| `نسق_الوقت` | `datetime.datetime.strftime` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `datetime_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
