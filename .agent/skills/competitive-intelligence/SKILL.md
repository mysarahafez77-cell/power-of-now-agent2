---
name: competitive-intelligence
description: Maps real B2C buying-situation alternatives and local Retail & F&B competitor benchmarks strictly from Agent 1 Supabase data, enforcing peer_match_type, market_role isolation, F&B menu proximity, and Observed/Inferred/Implication separation.
metadata:
  version: 1.0.0
  wave: wave-1
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/JaredYin/growth-skills/blob/main/skills/competitive-intelligence/SKILL.md
    - Local Agent 1: .agent/skills/competitor-profiling/SKILL.md (Observed / Inferred / Implication rules)
---

# Competitive Intelligence (Retail & F&B — B2C)

## الوظيفة (Role)
بناء خريطة تنافسية موثّقة ومؤرخة من بيانات **`Agent 1`** (دون أي أدوات SaaS/SEO مثل `Firecrawl` أو `DataForSEO`) تجيب على سؤال واحد: **إيه البدائل الحقيقية اللي العميل يقدر يختارها في نفس موقف الشراء، وإيه الفروق المرصودة فعلاً بيننا وبينهم؟** *(تدمج وتستغني عن `competitor-profiling` المنفصلة داخل `Agent 2`).*

## المدخلات (Inputs)
- حزمة **`Evidence Package`** وخصوصاً:
  - عناصر `peer_benchmark:*` مع `related_competitor` (`category`, `macro_sector`, `peer_match_type`, `market_role`, `governorate`)
  - بيانات كل براند من Supabase: `social_metrics`, `meta_ads`, `google_maps_data` (الموقع/الفروع/التقييم/ساعات العمل), `menu_items`, `brand_dna.offers_log`, `brand_dna.top_reels`, و`raw_comments_sample`
- مخرجات **`customer-research`** (أي منافسين ذكرهم الجمهور بالاسم أو بدائل عدم الشراء).

## خطوات العمل والمنهجية

### 1. تثبيت عقد الذكاء التنافسي (`Freeze The Intelligence Contract`)
حدد: **البراند المستهدف**، **السوق الجغرافي (`governorate`)**، **تاريخ الرصد (`evidence_cutoff`)**، و**أبعاد المقارنة لـ Retail & F&B في مصر:**
- الموقع والفروع وتجربة الشراء (للمطاعم: صالة / تيك أواي / دليفري داخلي أو تطبيقات؛ وللملابس/الريتيل: فرع / شحن / واتساب أو `DM` / سياسة الاستبدال)
- هيكلة المنيو / كتالوج التشكيلة (`menu_items`: للمطاعم فردي vs كومبو وتنوّع؛ وللملابس/الريتيل ستايلات ومقاسات وخامات وسياسة عرض السعر؛ مع استبعاد `archived_price` من السعر الحالي)
- شفافية الأسعار وشريحة السعر (`price_transparency` & `price_tier`)
- ميكانيكيات العروض (`offers_log`: عروض تشارك، خصومات موسمية، عروض أسبوعية)
- النشاط الإعلاني والعضوي (`meta_ads` النشطة، متابعين، أعلى Reels مشاهدة)
- السمعة وسلوك الرد (`google_rating`, `reviews_count` أو `unavailable`, `reply_behavior`).

### 2. قواعد القرب التنافسي الصارمة (`peer_match_type` & `market_role`)
1. **فصل السوق إلزامي:**
   - **`local_battlefield` (`Ismailia` فقط):** المنافسين المحليين الفعليين على نفس جيب ووقت العميل.
   - **`inspiration_lab` (`Cairo`, `Alexandria`, إلخ):** مرجع إلهام وأفكار وتنفيذ فقط — **ممنوع** اعتباره منافساً مباشراً يسحب زبون الإسماعيلية.
2. **فصل دقة التصنيف إلزامي (`peer_match_type`):**
   - **`exact_category`:** نفس التصنيف الفرعي بالظبط (مثال: `Men's Casual Wear` ضد `Men's Casual Wear`).
   - **`same_macro_sector`:** نفس القطاع العام فقط — **لا يُساوَى** بـ `exact_category` تلقائياً (مثلاً: `Men's Casual Wear` ضد `Women's Casual Wear` = جمهور مختلف، ليس منافساً مباشراً).
3. **ترتيب القرب في قطاع `F&B` عند `same_macro_sector`:**
   - راجع **`brand_name`** و**`menu_items`** (عند توفرها) لترتيب القرب حسب **موقف الشراء الفعلي**:
     - **بديل مباشر (`Direct Substitute`):** نفس المنتج الأساسي (مثلاً: **برجر ضد برجر** حتى لو أحدهما `Food & Beverage` والآخر `Takeaway & Fast Food`).
     - **بديل وجبة غير مباشر (`Indirect Meal Substitute`):** فئة طعام مختلفة تسد نفس الجوع/المناسبة (مثلاً: **برجر ضد بيتزا**).
     - **بديل السلوك/عدم الشراء (`Status Quo / Inaction`):** الأكل في البيت أو تأجيل الشراء.

### 3. فصل الطبقات الثلاث ومنع الادّعاء (`Observed / Inferred / Implication`)
مدمج حرفياً من قواعد `competitor-profiling`:
- **`Observed`:** ما ظهر فعلاً في Supabase مع المصدر والتاريخ.
- **`Inferred`:** قراءتك المنطقية لما رُصد — تُوسم بوضوح مع مستوى الثقة.
- **`Implication`:** ماذا قد يعني ذلك لنا، مصاغاً كخيار أو سؤال استراتيجي.
- **`Not observed ≠ absent`:** غياب إعلان في Meta Library أو غياب سعر أو تقييم لا يعني أن البراند لا يعلن أو ليس لديه ميزة — يُكتب "غير مرصود في تاريخ [كذا]".
- **`Never state motive`:** سجّل الفعل ("نزل عرض كومبو 250 ج") ولا تخمّن نيته ("لأن مبيعاته واقعة") ما لم يصرّح هو بذلك.
- **قيد الإعلانات المدفوعة:** رصد إعلان Meta نشط يثبت وجود الإعلان وقت السحب فقط — **لا يثبت** حجم الإنفاق أو المبيعات أو `ROAS` أو الربحية.

## المخرجات (Outputs)
1. **خريطة البدائل حسب موقف الشراء:** جدول يفصل بوضوح بين (`Direct Local`, `Indirect Local`, `Inspiration Lab`, `Inaction/DIY`) مع عمودي `peer_match_type` و`Buying-Situation Proximity`.
2. **مصفوفة المقارنة الموحّدة** (بالأرقام الفعلية فقط + `unavailable` لكل خانة ناقصة).
3. **3–5 نقاط فرق وفجوات مرصودة** مفصولة بـ `Observed` / `Inferred` / `Implication` مع ذكر `limitations`.
4. **ملاحظات `Market Share`:** ممنوع حساب حصة سوقية أو `TAM` من عدد المتابعين أو التقييمات.

## القيود والأدلة (Evidence & Limitations Rules)
- ممنوع استخدام `Firecrawl` / `DataForSEO` أو افتراض بيانات SEO غير موجودة في `Agent 1`.
- أي سعر موسوم `archived_price=true` (> 12 شهر) يُستبعد تماماً من مقارنة الأسعار الحالية ويُذكر فقط كأرشيف تاريخي.
- أي `reviews_count=null` يُكتب بصدق `unavailable (G20)` وليس `0`.

## التسليم للمهارة التالية (Handoff)
تُسلّم خريطة البدائل الحقيقية ومصفوفة المقارنة ونقاط التميّز والفجوات (وملاحظات `inspiration_lab` مفصولة) إلى **`positioning`**.

## المراجع الأصلية (Sources)
- [JaredYin/growth-skills — competitive-intelligence/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/competitive-intelligence/SKILL.md)
- المرجع المحلي المدمج: `power-of-now-os/.agent/skills/competitor-profiling/SKILL.md`
