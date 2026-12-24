---
name: retail-and-store-growth
description: Practical Egyptian store-level growth skill combining local Maps/NAP footfall, POS/cashier execution, margin-safe discount & clearance cadences, realistic small-shop loyalty, and repeat/win-back loops — strictly separating F&B from Apparel/Retail.
metadata:
  version: 1.0.0
  wave: wave-2b-2
  routing: conditional
  trigger_condition: "When auditing Maps/NAP footfall, POS/cashier execution, discount/clearance safety, or small-shop loyalty"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/local-marketing/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/discount-and-clearance/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/retention-and-winback/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/pos-marketing/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/loyalty/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/offers/SKILL.md
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/commercial-ops/references/retail-revops.md
---

# Retail & Store Growth (Egypt — Local Branches, Offers & Repeat Visits)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي توصية ولاء أو تسعير/خصم معتمدة على `< 5` نقاط `VoC` مستقلة تُوسم **`tentative`**.
>
> **الملكية الحصرية (`NAP`):** هذه المهارة هي **المالك الوحيد** لتدقيق وتوحيد **`NAP`** و`Google Maps` داخل `Agent 2` (تشير إليها `brand-management` كرابط فقط).

## الوظيفة (Role)
زيادة **الزيارات الفعلية للفرع (`Footfall`)، وتحويل الزائر لمشتري عند الكاشير (`POS`)، وحماية الهامش من فخ الخصومات الدائمة، وبناء تكرار شراء وولاء بسيط وواقعي** يناسب المحلات والمطاعم الصغيرة في مصر (بدون افتراض أنظمة CRM معقدة غير موجودة).

> **قاعدة فصل القطاع الصارمة:**
> - **عند `F&B`:** استخدم وحدات **`صالة / تيك أواي / دليفري / Dayparting / Add-ons`**.
> - **عند `Apparel / Retail`:** استخدم وحدات **`مقاسات / مواسم / تصفيات نهاية الموسم / تجربة داخل الفرع vs DM`** — صفر مصطلحات مطاعم!

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`**: `google_maps_data` (`address`, `phone`, `rating`, `reviews_count`, `opening_hours`), `social_metrics`, `brand_dna.offers_log`, `menu_items`, و`meta_ads`.
- مخرجات `Wave 1` و`Wave 2`: **`marketing-strategy`** (`Brand Tier` والقنوات المثبتة), **`market-research`** (المواسم), **`brand-management`** (اتساق `NAP` والفرع), و**`fnb-menu-engineering`** (للمطاعم فقط).
- بيانات العميل إن توفرت: عدد المعاملات اليومية، هامش الربح/الحد الأدنى للسعر (`margin floor`)، وحالة المخزون (`overstock` أو مقاسات مكدّسة).

## المحاور العملية الـ 4 (متكيفة لواقع مصر)

### 1. جذب `Footfall` المحلي (`Google Maps` + `NAP` + نطاق الفرع)
مستمد من `local-marketing`:
- **توحيد `NAP` (`Name / Address / Phone`):** نفس الاسم ونفس صياغة العنوان ونفس أرقام التليفون/الواتساب حرفياً عبر `Google Maps` و`Facebook` و`Instagram` و(إن وُجد) `TikTok`. **تنبيه دقة:** أي تضارب في العنوان أو ظهور رقمَي هاتف مختلفَين عبر القنوات يُعرَض بصيغة **"للتحقق والتوحيد"** (قد يكون فرعاً ثانياً/قديماً أو خطاً منفصلاً للواتساب/الطلبات وليس خطأً مؤكداً).
- **حياة بروفايل `Google Business Profile`:** توثيق الفرع، **ساعات عمل حقيقية** (وليس `"Always open"` غير مؤكد)، تحديث صور حديثة للواجهة والمنتجات، وتفعيل سمات الخدمة الفعلية (`Dine-in / Takeaway / Delivery` للمطاعم، أو `In-store shopping` للملابس).
- **عادة طلب المراجعة (`Review Habit`):** QR code على الكاشير أو فاتورة/كيس التسليم يوجّه العميل لتقييم تجربته بصدق على Maps — **مع منع شراء التقييمات أو التقييمات المزيفة** والرد على كل تقييم إيجابي أو سلبي.
- **الإعلانات الجغرافية (`Geo-Targeted Paid`):** عند توفر ميزانية معتمدة، استهدف نطاقاً جغرافياً حقيقياً حول الفرع برسالة محلية واضحة (اسم الشارع/المنطقة + العرض).

### 2. نقطة البيع داخل الفرع (`POS / Cashier` — من `pos-marketing`)
- **لافتات الكاشير والواجهة (`Window Clings` & `Counter Displays`):** نفس العرض ونفس السعر ونفس تاريخ الانتهاء المعلن على السوشيال (ممنوع اختلاف السعر بين الإعلان والكاشير!).
- **أسلوب `POS` حسب `Brand Tier`:** واضح ومباشر للعروض الاقتصادية؛ أنيق ومحدود للبراندات الأعلى.
- **قياس مبسّط بالمحل:** استخدام **كود خصم مكتوب على اللافتة** أو سؤال الكاشير السريع (`"شوفت العرض فين؟"`) لربط أثر الفرع بالسوشيال.

### 3. العروض والتصفيات بدون حرق البراند (`discount-and-clearance` + `offers` + `retail-revops`)
- **تجنّب فخ `"كل حاجة عليها عرض طول الوقت"` (`Always-On Sale Trap`):** كثرة الخصومات المتواصلة بتعلّم الزبون يستنى التخفيض وتخفض السعر المرجعي الفعلي للبراند.
- **بدائل أذكى للخصم العاري:**
  - **التجميع (`Bundling`):** للمطاعم: ربط صنف عالي الهامش/بطيء ببطل المنيو أو `Dayparting`؛ للملابس: طقم/باقة (`قطعة بطيئة + قطعة أساسية` أو `قطعتين بمقاسات متاحة`) بدل حرق سعر القطعة الجديدة.
  - **توقيت واقعي محدّد (`Time-boxed / End-of-Season`):** خصم متدرّج لنهاية الموسم أو خط متوقف فعلياً فقط — **ممنوع ادّعاء `"آخر فرصة"` أو `"قبل ما يخلص"` لمنتج بيتكرر تخزينه باستمرار** أو مقارنة سعر `"كان X وبقى Y"` بدون سعر سابق حقيقي وموثّق.
  - **حدّ أدنى للربح (`Margin Floor`):** إذا لم يوفّر العميل هامش الربح أو حالة المخزون، **نرفض تحديد نسبة خصم نهائية** ونطلب `margin floor` أولاً.
- **مؤشر العائد الترويجي (`Promotional Yield` — من `retail-revops`):** `الوحدات الإضافية المباعة فوق المعتاد ÷ إجمالي تكلفة العرض (خصم + إعلان + تجهيز)`. *(ملاحظة أمانة: أي أرقام Benchmark في المرجع الأمريكي إرشادية فقط وليست معايير مدقّقة للسوق المصري — نستخدمها كمعادلة قياس فقط عند توفر بيانات العميل).*

### 4. التكرار والولاء البسيط والواقعي (`retention-and-winback` + `loyalty`)
- **حالة العميل (`Retail Customer Lifecycle`):** مشترٍ أول مرة ← نشط ← معرض للانقطاع (`At-Risk`) ← منقطع (`Lapsed`) ← مرشح استرجاع (`Win-Back`).
- **مقاييس التكرار الأساسية:** **`RPR`** (`Repeat Purchase Rate`)، **`TBP`** (`Time Between Purchases`)، و**`Basket Size Growth` (`UPT / ATV`)** — وتُوسَم **`unavailable`** إذا لم تتوفر سجلات معاملات من العميل.
- **برامج ولاء واقعية لمحل مصري صغير (صفر تعقيد `SaaS CRM`):**
  - **للمطاعم (`F&B`):** كارت أختام ورقي أو رقم هاتف مسجّل بالكاشير (`"اطلب 5 مرات والخامسة بإضافة مجانية / خصم محدد"`) + تذكير واتساب بإذن العميل لعروض الويك إند أو `Dayparting`.
  - **للملابس (`Apparel / Retail`):** كود عميل دائم على الفاتورة / قائمة واتساب (`Broadcast` بإذن العميل) تمنح **`Early Access`** قبل التصفيات العامة أو أولوية حجز المقاسات الجديدة لمن سبق له الشراء أو سأل في `DM`.
- **قاعدة الاسترجاع المتدرّج:** تذكير لطيف ← تعزيز القيمة (صنف جديد / مقاسات وصلت) ← حافز محدّد ← سؤال سبب التوقف (لا تقفز لخصم عنيف لكل عميل منقطع تلقائياً).

## المخرجات (`Outputs`)
1. **خطة `Footfall & POS` السريعة** (فجوات `NAP` و`Maps` + لافتات الكاشير + طريقة القياس بالفرع).
2. **تدقيق مخاطر الخصومات** (هل يوجد `Always-On Sale Trap`؟ + بدائل `Bundling` أو `End-of-Season` مشروطة بـ `margin floor`).
3. **آلية ولاء واسترجاع بسيطة قابلة للتنفيذ فوراً** (متوافقة مع القطاع: `F&B` أو `Apparel/Retail`).
4. **قائمة البيانات الناقصة** (`margin floor`, `RPR/TBP`, حالة المخزون، وموافقة العملاء على تواصل واتساب).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تفترض وجود `CRM` أو تطبيق ولاء مدفوع** لمحل صغير قبل تأكيد العميل.
- **لا تحدد نسبة خصم نهائية** (خاصة `> 40%` أو تصفيات كبيرة) بلا `margin floor` وحالة مخزون مؤكدة.
- **لا تخلط لغة القطاعات:** التزم بوحدات `F&B` للمطاعم و`Apparel/Retail` للملابس فقط.
- أي أرقام `Benchmark` من `retail-revops.md` تُعامل كإرشاد هيكلي أجنبي لا كحقيقة للسوق المصري.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم إجراءات الفرع و`POS` والولاء والخصومات المشروطة إلى **`production-brief`** و**`marketing-plan`**، وتُراجَع نتائجها لاحقاً في **`performance-analysis`** ثم **`compound-learning`**.

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — local-marketing/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/local-marketing/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — discount-and-clearance/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/discount-and-clearance/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — retention-and-winback/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/retention-and-winback/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — pos-marketing/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/pos-marketing/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — loyalty/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/loyalty/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — offers/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/offers/SKILL.md)
- [sushpadhye6789/retail-marketing-skills — commercial-ops/references/retail-revops.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/commercial-ops/references/retail-revops.md)
