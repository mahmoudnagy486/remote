# تطبيق «ريموت» — حزمة الويب للتغليف فى APK

تطبيق ريموت IR أوفلاين. كل حاجة جوه الحزمة، مفيش نت ولا حساب ولا API.

## الملفات

```
index.html   الشاشة (HTML + CSS)
app.js       منطق التطبيق: الأقسام، البحث، الأجهزة، ريموت الشاشة/الرسيفر/التكييف، الإعدادات
ircode.js    تحويل الأكواد (protocol/address/command) إلى نبضات IR بالميكروثانية
fonts/       الخطوط: Amiri (400/700، خط أساسى) + كوفى/نسخ/سانس عريضة (OFL)
data.js      المكتبة: ريموتات الشاشات والرسيفرات (552 ريموت)
acmeta.js    فهرس التكييفات: ٤٢٤ موديل · ١٤٧ ماركة (Carrier الأول) — بيتحمّل مع الصفحة
acdata.js    أكواد التكييفات (١٦٣٩٥ كود) — بيتحمّل تلقائيًا أول مرة تفتح تكييف أو تبدأ مسح تكييف
irdata.js    نبضات جاهزة (٣٩٧١ كود) للبروتوكولات النادرة اللى مش بتتولّد فى المتصفح
famdata.js   عائلات الريموتات لوضع المسح (١٢١ رسيفر · ٨١ شاشة) مع أكواد باور/صوت/تقليب لكل عيلة
skybase.js   كود ريموت «سكاى لاين» الجاهز (عيلة NEC صينية، ٥٢ زرار)
```

## المطلوب من الغلاف الأصلى

0. **إذن `android.permission.TRANSMIT_IR`** فى المانيفست (ده اللى كان ناقص وخلّى الإرسال ما يخرجش).
1. WebView يفتح `file:///android_asset/index.html`، مع:
   - `settings.javaScriptEnabled = true`
   - `settings.domStorageEnabled = true`
   - `settings.allowFileAccess = true`
   - `settings.textZoom` ثابت 100
   - RTL مفعّل (التطبيق نفسه dir="rtl")
2. حقن الواجهة التالية قبل تحميل الصفحة (`addJavascriptInterface(..., "IRBridge")`):

```java
window.IRBridge = {
  hasEmitter(): boolean,                 // PackageManager.FEATURE_CONSUMER_IR + ConsumerIrManager.hasIrEmitter()
  model(): string,                       // Build.MANUFACTURER + " " + Build.MODEL
  transmit(carrierHz: number, patternJson: string): void
}
```

`patternJson` = JSON array من الأرقام بالميكروثانية: أول رقم = مدة تشغيل، التالى = إيقاف، وهكذا.
التنفيذ: `ConsumerIrManager.transmit(carrierHz, intArray)`.

### مرجع جافا (انسخه كما هو)

```java
private ConsumerIrManager ir;

@JavascriptInterface
public String transmit(int carrierHz, String patternJson) {
    try {
        if (ir == null) ir = (ConsumerIrManager) getSystemService(Context.CONSUMER_IR_SERVICE);
        if (ir == null || !ir.hasIrEmitter()) return "ERR:no-emitter";
        JSONArray a = new JSONArray(patternJson);
        int[] p = new int[a.length()];
        for (int i = 0; i < a.length(); i++) p[i] = a.getInt(i);   // ميكروثوانى زى ما هى
        ir.transmit(carrierHz, p);
        return "ok:" + carrierHz + ":" + p.length;
    } catch (Throwable t) {
        return "ERR:" + t.getClass().getSimpleName() + ":" + t.getMessage();
    }
}
```

قواعد إلزامية:
1. `@JavascriptInterface` **لازم** تكون على الميثود، وإلا النداء بيعدى بصمت من غير تنفيذ.
2. التوقيع لازم `(int, String)`. **مينفعش** `int[]` كمعامل — الجسر مش بيمرر مصفوفات.
3. `setJavaScriptEnabled(true)` قبل `addJavascriptInterface` وقبل `loadUrl`.
4. ما تقصّش المصفوفة ولا تحوّل µs→ms. ابعت القيم زى ما هى.
5. لو حصل استثناء، رجّعه كنص بدل ما تمسكه وتسيبه فاضى — الشاشة بتعرضه.

6. لازم `fonts/` و`acmeta.js` و`acdata.js` يتحطوا كـ assets جنب الصفحة (مسارات نسبية).
4. اسم التطبيق: **ريموت** · نسخة 1.0 · أيقونة بسيطة (ريموت/موجة).
5. مفيش أذونات مطلوبة غير `VIBRATE` (اختيارى، للتغذية اللمسية). مفيش إنترنت.

## سلوك الإرسال

- كل زرار بيبعت كود واحد عند اللمس. لو `IRBridge` مش موجود (فتح فى متصفح) الزرار بيلمع بس من غير إرسال.
- لو الجهاز مفيهوش إيميتر، التطبيق يفضل شغال كمكتبة؛ الأفضل الغلاف يعرض تنبيه مرة واحدة عند الفتح.

## البيانات

- Flipper-IRDB (CC0، بعد استبعاد الملفات الأقدم من commit 2319685)
- irdb (CSV: protocol/device/subdevice/function)
- SmartIR (MIT) لأكواد التكييفات الكاملة (Base64 → timings)

## البروفايلات الجاهزة

- **صن بلص داكى**: NECext عنوان `00FF`، أزرار بنفس ترتيب ريموت المستخدم.
- **سكاى لاين**: أقرب مجموعة شاسيه صينى بنفس ترتيب أزرار ريموت الشاشة.

## ملاحظة أداء

`data.js` حوالى 6.8 ميجا نص؛ الأفضل تحميله كـ asset عادى (مش base64) ومفيش داعى لتقسيمه. زمن الفتح على جهاز 2019 حوالى ثانية.
