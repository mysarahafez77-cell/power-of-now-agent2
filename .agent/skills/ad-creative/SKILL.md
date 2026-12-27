---
name: ad-creative
description: Localized Egyptian Retail & F&B ad creative skill (Meta/IG/FB/TikTok hooks, primary text, headlines, and creative iterations grounded in Agent 1 evidence) with zero SaaS/B2B jargon and Thumbstop -> Hold -> CTR -> Order diagnostic linkage.
metadata:
  version: 1.1.0
  wave: wave-2c
  routing: conditional
  trigger_condition: "When generating or iterating paid Meta/TikTok ad concepts, 3-part hooks, or creative hypotheses"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - Localized copy from Agent 1 Wing 3 (coreyhaines31/marketingskills — ad-creative/SKILL.md)
    - Local refs copied: references/hook-system.md, references/creative-roadmap.md, references/meta-creative-formats.md, references/short-form-video-specs.md
---

# Ad Creative (Retail & F&B — B2C Egypt)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي زاوية إعلانية أو اعتراض مبني على `< 5` نقاط `VoC` مستقلة يُوسم **`tentative`**.

## الوظيفة (Role)
كتابة وتقييم **الأفكار والهوكات والنصوص الإعلانية** (`Meta / IG / FB` و`TikTok` عند ثبوت وجوده) لقطاعي **`Retail & F&B`** في مصر بـ **عامية مصرية مباشرة ومقنعة** — مبنية حصرياً على أدلة `Agent 1` ولغة الجمهور الحقيقية، مع **فصل كامل** عن إدارة الميزانيات والمزايدات (`Paid Ads Execution` مستبعدة).

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`**: `meta_ads` النشطة، `offers_log`، `top_reels` (أعلى الهوكات مشاهدة)، `raw_comments_sample` (أسئلة واعتراضات العميل حرفياً)، و`menu_items`.
- مخرجات `Wave 1` و`Wave 2`: **`positioning`**, **`marketing-strategy`** (`Brand Voice` & `Brand Tier`), **`production-brief`** (`The One Message` و`Offer Terms` و`SKUs`), و**`compound-learning`** (ألا نعيد زاوية فشلت عند نفس العميل).
- أرقام أداء الإعلان إن وفّرها العميل (`Thumbstop / 3s view`, `Hold Rate`, `CTR`, رسائل/طلبات) — أو وسمها `unavailable`.

## المنهجية المتكيفة لمصر

### 1. الأوضاع العملية الـ 3 (`Modes`)
- **`Generate`:** إنتاج `2–4` زوايا إعلانية متمايزة (`segment × motivation × format`) مرتبطة بعرض حقيقي من `production-brief`.
- **`Iterate`:** تطوير نسخ جديدة من إعلان أو ريل ناجح بتغيير **متغير واحد فقط** (`Hook` بصري أو نصي أو `On-Ramp` أو عرض).
- **`Judge / Roadmap`:** ترتيب الأفكار بالأدلة قبل الصرف (`Evidence-Ranked Concepts`) من المرجع المحلي `references/creative-roadmap.md` (`Exploration` مقابل `Scaling`، وسلّم التكلفة `T1` تعديل سريع / `T2` ريمكس / `T3` تصوير جديد).

### 2. نظام الـ Hook الثلاثي المصري (`references/hook-system.md`)
في أي إعلان فيديو `9:16`، الـ Hook أول `0–3` ثوانٍ يتكوّن من **3 عناصر تكمل بعض بدون تكرار**:
- **`Visual Action`:** لقطة الحركة (مثال F&B: مطّة الجبنة أو فتح باكدج `عرض الماكس`؛ مثال Retail: مشية كاملة توضح تلبيس الجاكت داخل الفرع).
- **`Spoken Line`:** أول جملة عامية مباشرة تفتح السؤال أو العرض (`"2 برجر جامبو + 2 تويستر بـ 250 ج؟"` أو `"مقاسك بيحيرك في الجواكت؟"`).
- **`On-Screen Caption`:** سطر مختصر يقرأه اللي بيتفرج من غير صوت (`"الشارع التجاري — الإسماعيلية"` أو `"M–XXL | 999 ج"`).

**مثال مصفوفة تغطية الـ Hooks (صفوف متمايزة لا إعادة صياغة لنفس الجملة):**
`| # | Segment | Motivation (Verbatim) | Format | Visual Action | Spoken Line | Caption | Evidence Source |`

### 3. صيغ `Meta` المناسبة لمحلات مصر (`references/meta-creative-formats.md` + `references/short-form-video-specs.md`)
- **`F&B`:** لقطة تحضير حقيقية + كسر/قرمشة، مقارنة كومبو vs فردي، `Proof-First` (تقييم أو رد فعل حقيقي موثّق)، عرض ويك إند محدّد بوقت.
- **`Apparel / Retail`:** `Fit & Movement`، `Close-up` على الخامة والتقفيل، عرض الألوان والمقاسات بوضوح، رد على سؤال السعر والمقاس (مع إزالة احتكاك `hidden_dm` بعد موافقة العميل).
- **المواصفات الفنية الرأسية:** `1080×1920 (9:16)`، كل النصوص والسعر داخل المنطقة الآمنة في المنتصف، و`Captions` واضحة وثابتة للمشاهدة الصامتة.

### 4. الربط بقمع التشخيص (`Diagnostic Funnel` ← `performance-analysis`)
لا تحكم على الإعلان من `ROAS` وحده أو من `Views` وحدها:
- `Thumbstop (3s)` ضعيف ← غيّر الـ `Visual Action` والـ `Caption`.
- `Hold Rate (3s–15s)` ضعيف ← عدّل الـ `On-Ramp` (اربط الجملة التانية بوعد الـ Hook مباشرة).
- `CTR` / رسائل ضعيفة ← وضّح السعر/العرض/الـ `CTA`.
- رسائل بدون بيع/زيارة ← راجع الاحتكاك بعد الضغط (رد `DM`، توافر المقاس، ساعات العمل، وتطابق `POS`).

### 5. قالب الكاروسيل عالي التحويل وتشخيص الهوك المصري (`Carousel Blueprint & Hook Diagnostics`)

**أ) هيكل الكاروسيل (`4–6` شرائح مرنة حسب الدليل الفعلي لمحلات مصر):**
| الشريحة | الدور | المحتوى المطلوب (قطاعياً) |
|---|---|---|
| **1: Hook** | توقيف التمرير | سؤال أو مشكلة حرفية من `VoC` أو سعر/عرض حقيقي محدد + صورة منتج أساسية تحدد الهوية البصرية لباقي الشرائح |
| **2: Pain / Reveal** | تسمية المعاناة اليومية | موقف حقيقي في الإسماعيلية/المدينة (مثال ملابس: طلب السعر في الخاص وانتظار الرد؛ مطاعم: كومبو غالي على فرد واحد) |
| **3: Proof / Detail** | إثبات مرئي ملموس | `Close-up` للخامة/المقاس/المكونات أو تقييم حقيقي موثّق (بدون أرقام مخترعة) |
| **4: Solution / Option** | الحل أو مقارنة الخيار | الفرق بين الصنف الفردي والكومبو أو جدول المقاسات والألوان بوضوح |
| **5: Offer** | شروط العرض كاملة | السعر `[سعر يُؤكَّد]` + ما يشمله العرض + مدة/منطقة التوصيل أو الاستبدال المثبتة |
| **6: Single CTA** | إجراء إغلاق واحد | `"ابعت مقاسك في واتساب"` أو `"عنوان الفرع ومواعيد العمل [تُؤكَّد]"` |

*(قواعد تنفيذ: مقاس `4:5` لـ IG/FB أو `9:16` بصيغة `JPG/PNG` لـ TikTok. المنطقة الآمنة: في `9:16` اترك أسفل `~26%` (`500px` على `1080×1920` وفق `short-form-video-specs.md`) وفي `4:5` اترك هامشاً سفلياً لتجنب عناصر الواجهة، مع توحيد ألوان وخط الشريحة `1` على باقي الشرائح.)*

**ب) تشخيص الهوك حسب وعي العميل ومطابقة الوعد (`DR Hook Diagnostics`):**
*(تصنيفات وعي داخلية لاختيار الهوك فقط؛ ممنوع كتابتها للمالك، متوافقة مع `positioning §2.2`)*
- **واعي بالمشكلة (`Problem-Aware`):** ابدأ بالمشكلة اليومية بلغة العميل الحرفية (`VoC`). لو `VoC < 5` يُوسم **`tentative`**.
- **عارف الحل (`Solution-Aware`):** ابدأ بميزة التميّز المثبتة (طريقة التحميص، نوع الخامة، حجم الوجبة الفعلي).
- **عارف البراند (`Product-Aware` / `Most-Aware`):** ادخل فوراً على العرض، السعر، الإثبات، وحل الاعتراض المباشر.
- **فحص إجباري قبل الاعتماد (`Pass/Fail`):**
  1. `Promise-Match`: نفس العرض والسعر اللي في الهوك يظهر في أول شاشة من المنيو أو رد `DM` أو واتساب.
  2. `Specificity`: رقم، اسم صنف، خامة، أو شارع فعلي بدل الصفات العامة.
  3. `Single Variable`: عند تطوير نسخة ثانية غيّر الهوك أو `On-Ramp` فقط (ثبّت باقي الشرائح/الفيديو).

## المخرجات (`Outputs`)
1. **حزمة `2–4` زوايا إعلانية** متمايزة (كل زاوية بـ `Primary Text` مصري + `Headline` + `CTA` + `Hook` ثلاثي + `Evidence Source`).
2. **فرضية اختبار واضحة** لكل نسخة (المقياس المتوقع + المقارنة + الاتجاه).
3. **خريطة التشخيص المتوقعة** المرتبطة بـ `performance-analysis` (إيه اللي هنعدله لو `Thumbstop` أو `Hold` أو `CTR` ضعف).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا لغة `SaaS` أو `B2B`** (`demo`, `trial`, `seat`, `workflow`).
- **لا ادّعاءات مخترعة:** ممنوع اختراع أرقام توفير، ضمانات خامة، أو تقييمات عملاء غير مثبتة.
- أي عرض أو سعر في الإعلان لازم يطابق **`production-brief`** حرفياً (`Cross-Channel Consistency`).
- **لا تُدِر ميزانيات أو تنشر إعلانات مباشرة** (`Paid Ads Execution` مستبعدة) — سلّم مسودات للاعتماد البشري (`Human Approval`).
- راجع بوابة النظافة (`Arabic AI-Tells & Hygiene Gate`) في مهارة `copywriting`.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم النصوص والهوكات إلى **`copywriting`** (للصقل النهائي) و**`video`** (لترجمة الـ Hook إلى `Beat Sheet` للمونتاج)، وبعد التشغيل تُقرأ نتائجها عبر **`performance-analysis`**.

## المراجع الأصلية (`Sources`)
- نسخة موطّنة من `Wing 3` (`coreyhaines31/marketingskills` — `ad-creative/SKILL.md`).
- مراجع محلية مرفقة داخل مجلد المهارة: `references/hook-system.md`، `references/creative-roadmap.md`، `references/meta-creative-formats.md`، و`references/short-form-video-specs.md`.
