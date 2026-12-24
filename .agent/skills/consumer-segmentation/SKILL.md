---
name: consumer-segmentation
description: Turns B2C customer research and Agent 1 Evidence Package signals into decision-changing Retail & F&B consumer segments (individual, family, friends, dine-in vs delivery, basket size, price sensitivity, geography) with clear eligibility and exclusion rules.
metadata:
  version: 1.0.0
  wave: wave-1
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/JaredYin/growth-skills/blob/main/skills/icp-segmentation/SKILL.md
---

# Consumer Segmentation (Retail & F&B — B2C)

## الوظيفة (Role)
تحويل مخرجات `customer-research` وأدلة `Agent 1` إلى **شرائح مستهلكين B2C تغيّر القرار فعلاً** (عرض مختلف، سعر مختلف، قناة مختلفة، أو رسالة مختلفة) — مع استبدال كل وحدات B2B القديمة (`account/seat/firmographics`) بوحدات Retail & F&B الحقيقية في مصر.

## المدخلات (Inputs)
- مخرجات **`customer-research`**: الـ `Themes`، `Counterevidence`، `B2C Personas` المبدئية، و`Research Gaps`.
- من **`Evidence Package`**:
  - `menu_items` / كتالوج التشكيلة والمقاسات (للمطاعم: فردي `servings=1` مقابل كومبو/تشارك `is_combo=true, servings>=2`؛ وللملابس/الريتيل: قطعة فردية مقابل طقم/باقة ومقاسات/مواسم)
  - `brand_dna.offers_log` و`meta_ads` (أنواع العروض المرصودة: فردي، دويتو، عائلي، أكيلة، أو عروض موسمية/قطع مختارة)
  - `google_maps_data` (نطاق الفرع الجغرافي، وقنوات صالة/دليفري أو فرع/شحن و`DM` إن ذُكرت)
  - `brand.governorate` و`market_role` (`local_battlefield` vs `inspiration_lab`).

## خطوات العمل والمنهجية

### 1. تثبيت الوحدة والقرار (`Freeze Unit And Decision`)
حدد قبل أي تقسيم:
- **القرار اللي التقسيم هيغيّره:** (تصميم عرض / اختيار قناة / رسالة محتوى / استهداف جغرافي). إذا كانت المجموعة لا تغيّر أي قرار عملي، تُصنَّف **`Analytical Cut`** وليس **`Operating Segment`**.
- **الوحدة (`B2C Unit`):** افصل بوضوح بين:
  - **المستفيد/الآكل/المرتدي (`Individual` / `Household` / `Friend Group`)**
  - **المناسبة (`Occasion`):** للمطاعم: خروجة صالة (`Dine-in`) مقابل طلب سريع (`Takeaway`) مقابل دليفري بيت/شغل (`Delivery`)؛ وللملابس/الريتيل: زيارة فرع مقابل شحن/`DM` مقابل مناسبة/موسم/ويك إند
  - **المعاملة (`Transaction / Basket`):** وجبة/قطعة فردية vs سلة عائلية أو عرض مشاركة (`Combo / Bundle`) أو طقم/باقة ملابس
  - **الحساسية السعرية (`Price Sensitivity`):** الباحث عن أرخص صفقة/خصم vs القيمة مقابل السعر vs الجودة والتجربة
  - **النطاق الجغرافي (`Catchment Area`):** نفس الحي/الشارع/المدينة (مثل الإسماعيلية فقط لـ `local_battlefield`).

### 2. بناء الشرائح المغيّرة للقرار (`Build Decision-Changing Segments`)
لكل شريحة مرشحة طبّق السلسلة دي كاملة:
```text
Decision → Observable B2C Condition → Segment Rule → Evidence (`source` + `captured_at`) → Differentiated Action (Offer / Channel / Message) → Guardrail / Limitation
```
لكل شريحة حدد أيضاً:
- **قاعدة الأهلية (`Eligibility`)** و**قاعدة الاستبعاد (`Exclusions`)** (مين **مش** ضمن الشريحة دي).
- **كيفية التعرّف وقت القرار (`Decision-Time Signal`):** إزاي هتظهر في سلوك الطلب أو التعليق أو التوقيت (بدون افتراض داتا CRM مش موجودة).
- **حالة الدليل:** `verified` (مرتبط بسعر/عرض/تعليق متكرر) \| `inferred` (استنتاج يحتاج تأكيد العميل) \| `unavailable`.

## المخرجات (Outputs)
1. جدول **B2C Segments** (2–4 شرائح كحد أقصى؛ لو الأدلة ضعيفة يُكتفى بشريحة أساسية + فرضية شريحة ثانية للتأكيد):
   `| Segment | Unit & Occasion | Price / Basket Signal | Evidence Status | Differentiated Action | Exclusion |`
2. قائمة **`Analytical Cuts`** (ملاحظات غير جاهزة كشريحة تشغيلية).
3. قائمة الأسئلة المطلوبة من العميل/مبيعات الكاشير لتأكيد الشرائح (مثل نسبة الصالة vs الدليفري أو الفرع vs الشحن/`DM`، ومتوسط الفاتورة/سلة الشراء الفعلي).

## القيود والأدلة (Evidence & Limitations Rules)
- **فصل `Client ICP` عن `Buyer Persona`:** الشرائح هنا خاصة بـ **مشتري البراند النهائي (`B2C Buyer`)** فقط — وليست `Client ICP` الخاص بصيد عملاء الوكالة. أي شريحة/برسونا مستندة إلى `< 5` نقاط `VoC` مستقلة تُوسم **`tentative`**.
- ممنوع استخدام مصطلحات B2B (`firmographics`, `buying committee`, `seats`, `arr/acv`).
- ممنوع افتراض نسبة مئوية لحجم كل شريحة أو متوسط فاتورة فعلي (`AOV`) ما لم يمدّنا بها العميل في `client_briefs`.
- أي عرض كومبو منشور (`is_combo=true`) هو دليل على **استهداف البراند** لشريحة مشاركة/عائلة — وليس دليلاً تلقائياً على حجم مبيعاتها.
- التزم بفصل `client_briefs` وبقاعدة `Client Isolation`.

## التسليم للمهارة التالية (Handoff)
تُسلّم الشرائح المرتبطة بموقف الشراء (`Buying Situation`) وقواعد الاستبعاد والفجوات إلى **`positioning`** (بالتوازي مع مخرجات `competitive-intelligence`).

## المراجع الأصلية (Sources)
- [JaredYin/growth-skills — icp-segmentation/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/icp-segmentation/SKILL.md)
