---
name: fnb-menu-engineering
description: F&B-only menu engineering skill for Egypt (range role adaptation, Stars/Plowhorses/Puzzles/Dogs matrix gated on Food Cost % & sales volume, combo/add-on architecture, dine-in vs delivery vs aggregators, and margin-safe dayparting). Never activate for Apparel/Retail brands.
metadata:
  version: 1.0.0
  wave: wave-2a
  routing: conditional
  trigger_condition: "ONLY when brand.macro_sector == 'F&B' and menu/offer optimization is requested"
  domain: F&B Only (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/range-review/SKILL.md
---

# F&B Menu Engineering (Egypt — B2C Only)

> **حارس القطاع الصارم (`Sector Guard`):** هذه المهارة مخصّصة **حصرياً** لقطاع المطاعم والأغذية (`macro_sector == "F&B"`). **يُمنع تفعيلها** لبراندات الملابس أو الريتيل أو أي `category` غير غذائي. إذا تسلل أي صنف غير غذائي إلى `menu_items`، يُرفض فوراً ويُسجّل كـ `data_gap` للمراجعة.
>
> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي تعميم لرد فعل العملاء على صنف أو سعر من أقل من **`5` نقاط `VoC` مستقلة** يُوسم **`tentative`**.

## الوظيفة (Role)
تحويل بيانات المنيو والعروض المرصودة من **`Agent 1`** (مع بيانات التكلفة والمبيعات إن وفّرها العميل) إلى قرارات واضحة لهيكلة المنيو: **إيه الأصناف اللي بتجيب رِجل (`Hero`)، وإيه اللي بيحمي الهامش، وإزاي نصمّم الكومبو والـ Add-ons وعروض أوقات الركود (`Dayparting`) بدون حرق السعر الأساسي**.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** الموحّدة مع التحقق المسبق من `brand.macro_sector == "F&B"`:
  - `public.menu_items` (`item_name`, `section`, `price_egp`, `original_price_egp`, `is_combo`, `servings`, `archived_price`, `published_at`)
  - `brand_dna.offers_log` و`meta_ads` (العروض الترويجية المرصودة وميكانيكيات السعر والتفاعل)
  - `brand_dna.top_reels` (أكثر الأصناف/الكومبو ظهوراً وتفاعلاً)
  - `google_maps_data` (وجود صالة / فروع / ساعات عمل إن وُجدت)
  - `client_briefs` (إن أمدّنا العميل بـ `Food Cost %`، مبيعات كل صنف، تكلفة التغليف، وعمولة تطبيقات التوصيل)
- مخرجات `Wave 1`: **`consumer-segmentation`**, **`competitive-intelligence`**, و**`marketing-strategy`** (`Brand Tier` والقنوات المثبتة).

## المنهجية والضوابط

### 1. استلهام أدوار الأصناف (`Range Role` — من `range-review`)
لكل صنف أو باقة في المنيو دور استراتيجي محتمل (ليس كل صنف لازم يكون الأعلى مبيعاً):
- **`Hero / Traffic-Driver`:** يجذب الزبون للبراند أو الطلب الأول حتى بهامش أقل، تمهيداً لإضافة أصناف أو تكرار الطلب.
- **`Margin-Driver`:** محرك الربح الفعلي (أصناف/إضافات أو باقات عالية الهامش).
- **`Range-Completeness`:** صنف يُكمل الاختيار (بديل دجاج/لحم/أطفال/صوص) عشان الزبون ما يهربش لمنافس.
- **`Declining / No Clear Role`:** مرشح للتبسيط أو التعديل بعد ثبوت ضعف المبيعات وغياب الدور الاستراتيجي.

### 2. مصفوفة **`Stars / Plowhorses / Puzzles / Dogs`** (مع بوابة بيانات صارمة)
المصفوفة تقيس محورين فقط: **الشعبية (`Unit Sales Volume`) × هامش الربح (`Contribution Margin / Food Cost %`)**:
- **`Stars`:** شعبية عالية + هامش عالٍ ← ثبّت جودته وحافظ عليه كبطل للبراند.
- **`Plowhorses`:** شعبية عالية + هامش أقل ← صغّر التكلفة بلا مساس بالجودة، أو اربطه بـ Add-ons عالية الهامش.
- **`Puzzles`:** شعبية أقل + هامش عالٍ ← أعد تسويقه وتصويره وموضعه في المنيو/الريلز.
- **`Dogs`:** شعبية أقل + هامش أقل ← مرشح للإزالة أو الاستبدال.

> **قاعدة منع الاختلاق (`Strict Gate`):** إذا كان `Food Cost %` أو حجم مبيعات كل صنف (`unit sales`) غير متاحَين في البيانات، **يُمنع منعاً باتاً** تصنيف أي صنف كـ `Star` أو `Dog` نهائي. يُوسم الصف بوضوح **`draft / missing_cost_or_volume`**، ويُكتفى بتصنيف **الأدوار المرصودة من الظهور والسعر فقط**: `individual / combo / price_role (entry | anchor | sharing)`.

### 3. هندسة الكومبو ووجبات المشاركة والـ Add-ons
- **`Anchor`:** صنف فردي واضح السعر يثبّت مرجعية القيمة في ذهن العميل قبل عرض الكومبو.
- **`Attach / Upsell`:** بطاطس محمّلة، صوصات، مشروب، أو قطعة إضافية لرفع متوسط السلة (`ATV`) وحماية الهامش.
- **حماية الهامش في الكومبو:** تجنّب تكرار نفس الخصم العنيف على كل الأصناف الأساسية؛ وجّه العروض نحو باقات المشاركة أو الأصناف اللي هامشها يسمح بالخصم.
- **تحذير التداخل (`Cannibalization`):** راقب لو أغلبية المنيو المرصود عبارة عن كومبوهات (`is_combo=true`) مما قد يطمس أسعار الأصناف الفردية ويصعّب تقييم القيمة.

### 4. توازن القنوات (`Dine-in` vs `Own Delivery` vs `Aggregators`)
- افصل هيكل التسعير والعبوة بين: **الصالة (`Dine-in`)**، **التيك أواي (`Takeaway`)**، **الدليفري الداخلي (`Own Delivery`)**، و**تطبيقات التوصيل (مثل `Talabat`)**.
- **لا تفترض أبداً** وجود تطبيقات توصيل أو عمولة معينة إلا لو كانت **مثبتة في بيانات `Agent 1` أو `client_briefs`**.
- إن وُجدت تطبيقات توصيل: تحقّق من تغطية العمولة والتغليف وعدم خسارة الصنف نفسه، ومعالجة الفارق كمنيو مُختار (`curated delivery menu`).

### 5. عروض أوقات الركود (`Dayparting`) بدون حرق السعر الأساسي
- ابنِ عروضاً **محدّدة بوقت/يوم فقط** (مثل: `Lunch Box` في ساعات ما بعد الظهر أو `Mid-week` للشلل) بدل خصم شامل يعلّم الزبون يستنى التخفيض.
- اربط كل مقترح `Dayparting` بشرطين قبل التنفيذ: **ساعات العمل الفعلية** (`opening_hours`) و**تأكيد هامش الربح** من العميل.

### 6. استكشاف **`WTP` (`Van Westendorp`)** — داخلي فقط مع المالك
تُستخدم مع **`Food Cost %`** عند دراسة تسعير صنف بطل أو كومبو جديد:
1. عند أي سعر يعتبر الزبون الصنف/الكومبو **غالياً جداً** ولن يطلبه؟
2. عند أي سعر **يشك في جودته أو كميته**؟
3. عند أي سعر يراه **غالياً لكنه ممكن يجرّبه**؟
4. عند أي سعر يراه **صفقة لقطة**؟
- **تحذير `Zero Assumptions`:** هذه الأسئلة **للاستكشاف في اجتماع العميل (`client_briefs`) فقط**. ممنوع اختلاق إجاباتها أو عرض نقاط تقاطع كإثبات لزيادة المبيعات أو الربحية بدون بيانات بيع/اختبار فعلي.

## المخرجات (`Outputs`)
1. جدول **تدقيق أدوار المنيو (`Observed Menu Roles`)** يفصل بين `individual / combo / archived_price` + عمود `Matrix Status` (`draft / missing_cost_or_volume` عند غياب التكلفة/المبيعات).
2. **خطة كومبو / Add-ons مبدئية** (`Anchor` / `Attach` / مخاطر الـ `Cannibalization`).
3. **مصفوفة توازن القنوات** (فقط للقنوات المثبتة، مع `unavailable` لباقي القنوات).
4. **1–3 أفكار `Dayparting`** مشروطة بالهامش وساعات العمل.
5. **قائمة الأسئلة الإلزامية للعميل** لسد الفجوات (`Food Cost %`، أعلى 5 وأقل 5 أصناف مبيعاً، ساعات الذروة vs الركود، وجود/عمولة `Talabat` إن وُجدت).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **حارس القطاع:** ارفض التشغيل تماماً إذا كان `macro_sector != "F&B"`.
- استبعد أي صنف موسوم `archived_price=true` (> 12 شهر) من التسعير الحالي وسجّله كأرشيف فقط.
- لا تفترض `Food Cost %` قياسي أو نسبة مبيعات صالة vs دليفري بلا دليل من العميل.
- التزم بقواعد الحوكمة الـ 8 و[`power-of-now-marketing-rules.md`](../power-of-now-marketing-rules.md).

## التسليم للمهارة التالية (`Handoff`)
تُسلّم الأصناف/الكومبوهات المرشحة للظهور والعروض المشروطة بالهامش (بعد موافقة العميل) إلى **`content-calendar`** و**`production-brief`** (واستعداداً لاحقاً لـ `marketing-plan` في `Wave 2B`).

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — range-review/SKILL.md (`## The Review Framework`)](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/range-review/SKILL.md)
