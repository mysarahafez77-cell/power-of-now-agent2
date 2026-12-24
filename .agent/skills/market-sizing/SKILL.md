---
name: market-sizing
description: OPTIONAL ON-DEMAND ONLY — Bounded demand and opportunity sizing (universe -> serviceable -> reachable -> qualified -> attainable) for new branch openings, new cities, or new categories in Egypt. Never auto-run for existing monthly shop audits.
metadata:
  version: 1.0.0
  status: optional-on-demand
  routing: conditional
  trigger_condition: "ONLY for new branch openings, new cities/governorates, or brand-new categories — NEVER auto-run for existing shop audits"
  wave: wave-2c
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/JaredYin/growth-skills/blob/main/skills/market-sizing/SKILL.md
---

# Market Sizing — Egypt Retail & F&B

> **`STATUS: OPTIONAL — ON-DEMAND ONLY`**
> هذه المهارة **ليست جزءاً من التحليل الشهري أو الأسبوعي لمحل أو مطعم قائم**. تُستدعى **فقط** عند دراسة قرار توسّع هيكلي:
> 1. **افتتاح فرع جديد** في حي أو منطقة مختلفة، **أو**
> 2. **دخول محافظة/مدينة جديدة**، **أو**
> 3. **إطلاق فئة منتجات/خط جديد تماماً**.

## الوظيفة (Role)
بناء تقدير طلب وحجم فرصة **محكوم بحدود ونطاقات عدم يقين واضحة** لقرار توسّع جغرافي أو فئوي — بتعريف كل طبقة ووحدة قبل إطلاق أسماء `TAM / SAM / SOM`، وبمنع حساب حصص سوقية زائفة من عدد متابعي السوشيال أو نتائج البحث.

## المدخلات (`Inputs`)
- **عقد القرار (`Decision Trigger`):** لماذا نُقدّر الحجم الآن؟ (فرع جديد / مدينة جديدة / فئة جديدة).
- مصادر رسمية أو موثّقة ومؤرّخة **إن توفرت** (تعداد سكاني للمنطقة، عدد أسر/طلاب، أسعار متوسطة فعلية، طاقة تشغيل الفرع القصوى).
- مخرجات `market-research` (الموسمية ومخاطر القوة الشرائية) و`competitive-intelligence` (الكثافة الظاهرية للمنافسين المحليين).
- **ما لا يتوفر من بيانات رسمية** يُعلَن صراحةً **`unavailable`**.

## المنهجية المدمجة (`JaredYin/market-sizing`)

### 1. تجميد عقد السوق (`Freeze The Market Contract`)
قبل أي عملية حسابية، ثبّت:
- **الحد الجغرافي:** حي / شارع / مدينة (لا تخلط الإسماعيلية كلها بقطر توصيل `3 كم` حول الفرع).
- **الوحدة (`Unit Compatibility`):** لا تجمع "سكان" مع "أسر" مع "طلبات" مع "متابعين" كأنها نفس الشيء! حدّد صراحةً: **شخص / أسرة / طلب شهري / سلة شراء (`AOV`) / فترة زمنية / عملة (`EGP`)**.
- **التمييز بين حالات السعر والمال:** السعر المعلن (`List`) ≠ السعر الترويجي الفعلي (`Realized`)؛ `GMV` ≠ صافي الربح (`Contribution`).
- **حالات الدليل:** `verified` \| `inferred` \| `unavailable` \| `not applicable`.

### 2. تعريف طبقات السوق قبل تسميتها (`Define Market Layers Before Naming Them`)
```text
Bounded Universe (إجمالي السكان/الأسر في النطاق الجغرافي المحدد)
  → Demand with Job/Trigger (من لديهم الحاجة والمناسبة فعلاً)
  → Serviceable Demand (ما يقدر الفرع وطاقته وساعات عمله ودليفري/شحنه يخدمه فعلاً)
  → Reachable Demand (من نقدر نوصلهم فعلاً بقنواتنا وميزانيتنا)
  → Qualified Demand (المناسب للسعر والموقع والجاهز للشراء)
  → Attainable Scenario (نطاق مشروط بالمنافسة والتنفيذ والزمن — ليس وعداً!)
```
*لا توجد معادلة سحرية عامة لـ `TAM / SAM / SOM`؛ كل اسم يُربط بطبقته ووحدته وافتراضاته بالضبط.*

### 3. طرق التقدير المتعددة وإرجاع النطاقات (`Ranges, Not False Precision`)
- **`Bottom-Up` (الأصدق للمحلات):** عدد الكيانات المؤهلة × تكرار الطلب الطبيعي × قيمة السلة المتوقعة (بمدى منخفض/متوسط/مرتفع).
- **`Supply / Capacity-Side`:** طاقة المطبخ/الفرع/المخزون القصوى في اليوم × أيام العمل (سقف عملي لا يمكن تجاوزه مهما كبر السوق).
- **`Top-Down`:** فقط عند توفر إحصاء رسمي مؤرّخ ومُصفّى بوضوح.
- **ممنوع الرقم المفرد المصطنع:** أرجع دائماً **نطاقات (`Low / Base / High`)** وبيّن أي افتراض واحد يغيّر النتيجة أكثر من غيره (`Sensitivity`).

## المخرجات (`Outputs`)
1. **`Market Contract`** مجمّد (الحد الجغرافي، الوحدة، الفترة، العملة، والاستثناءات).
2. **خريطة الطبقات الـ 6** مع مصادر كل طبقة وحالة الدليل (`verified / inferred / unavailable`).
3. **نطاقات السيناريوهات (`Low / Base / High`)** + سقف الطاقة التشغيلية للفرع (`Capacity Check`).
4. **قائمة الافتراضات الحاكمة والبيانات المطلوب التحقق منها ميدانياً** قبل توقيع إيجار أو صرف رأس مال.

## القيود والأدلة (`Evidence & Limitations Rules`)
- **يُمنع تفعيل هذه المهارة تلقائياً** في التحليل الدوري لبراند قائم (تعمل **عند الطلب فقط**).
- **ممنوع حساب حصة سوقية (`Market Share`)** من عدد المتابعين على Facebook/Instagram أو عدد المراجعات أو نتائج بحث Google.
- **ممنوع ضرب إجمالي سكان المدينة × سعر الصنف** واعتباره سوقاً قابلاً للتحقيق.
- حجم السوق وحده لا يعتمد فتح فرع — يتطلب موافقة بشرية ومراجعة مالية/تشغيلية مستقلة (`Human Approval`).

## التسليم للمهارة التالية (`Handoff`)
تُسلّم النطاقات والمخاطر إلى المالك (`Open Decisions`) و**`marketing-plan`** فقط عند اعتماد دراسة التوسّع.

## المراجع الأصلية (`Sources`)
- [JaredYin/growth-skills — market-sizing/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/market-sizing/SKILL.md)
