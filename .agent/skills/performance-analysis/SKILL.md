---
name: performance-analysis
description: Evidence-bounded performance review skill for Egyptian Retail & F&B merging marketingskills analytics rules (compute don't eyeball, match closed windows, findings vs cause hypotheses) with JaredYin growth-operating-review rigor and logical links to hook-system Diagnostic Funnel and creative-roadmap Retro.
metadata:
  version: 1.0.0
  wave: wave-2b-1
  routing: conditional
  trigger_condition: "When historical brand_snapshots or client-provided ad spend/sales/message metrics are available for review"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/coreyhaines31/marketingskills/blob/main/skills/analytics/SKILL.md
    - https://github.com/JaredYin/growth-skills/blob/main/skills/growth-operating-review/SKILL.md
    - Local Agent 1 logical refs (pending Wave 2B Wing 3 migration): ad-creative/hook-system (Diagnostic Funnel), ad-creative/creative-roadmap (Monthly Creative Retro)
---

# Performance Analysis (Retail & F&B — B2C Egypt)

## الوظيفة (Role)
قراءة أداء المحتوى والإعلانات والعمليات بصدق رقمي صارم: **حساب الأرقام من صفوفها الفعلية، مطابقة النوافذ الزمنية المغلقة، وفصل الملاحظة المرصودة (`Observed Finding`) عن فرضية السبب (`Cause Hypothesis`)** — بدون تجميل أو قفزات سببية أو حساب `ROAS`/`CAC` على بيانات ناقصة.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** ولقطات **`brand_snapshots`** التاريخية (`social_metrics`, `top_reels`, `offers_log`, `meta_ads`, `google_maps_data`).
- خطة/بريف الفترة المُراجَعة من **`marketing-plan`** و**`production-brief`** (`Campaign Contract` والهدف المعلَن).
- أرقام العميل الفعلية إن أمدّنا بها في `client_briefs` (إنفاق إعلاني فعلي، مبيعات/طلبات مغلقة، عدد رسائل/مكالمات مؤهّلة، مرتجعات/إلغاءات) — وإلا تُعلَن **`unavailable`**.

## القواعد التحليلية الإلزامية

### 1. احسب ولا تلمح بالعين (`Compute, Don't Eyeball` — من `analytics/SKILL.md`)
- كل مجموع أو نسبة أو فرق يُحسَب من الصفوف الفعلية بدقة (مع ذكر `n` حجم العينة)، لا بالتقدير الذهني.
- افصل أداء كل قناة/منشور/حملة على حدة؛ **لا تخلط** رقم فيديو `Facebook` مع `TikTok` أو `Instagram` وتسمّيه "أداء المحتوى".
- **تطابق المقام (`Denominator Match`):** نسبة `view/follower %` لأي منشور تُقسَم **حصرياً** على متابعي **نفس المنصة** فقط (مثال: فيديو `Facebook` لـ `Burger House` يُقسَم على متابعي `Facebook = 38K` ← `74K = ~194.7%` و`11K = ~28.9%`)، **ويُمنع** قسمته على إجمالي المتابعين المجمّع عبر المنصات (`~46K`).
- تحقّق من جودة التفاعل قبل الاحتفاء به: استبعد ردود البراند نفسها والتعليقات المكررة/السبام إن رُصدت.

### 2. طابق النوافذ الزمنية المغلقة (`Match Observation Windows`)
- **قاعدة صارمة لا استثناء فيها:** يُمنع حساب **`ROAS`** أو **`CAC`** أو **معدل تحويل (`CVR`)** إذا:
  1. كانت أرقام الإنفاق الإعلاني أو المبيعات/الطلبات الفعلية **`unavailable`**، **أو**
  2. كانت نافذة الإنفاق **لا تطابق** نافذة المبيعات/التحويل (مثلاً: إنفاق شهر كامل ÷ مبيعات أسبوع واحد).
- في هذه الحالة تُكتب النتيجة صراحةً: **`unavailable — missing matched spend/sales window`** مع تحديد البيان الناقص بالظبط لتوفيره قبل أي قرار ميزانية.
- الفترة غير المكتملة أو الحملة التي ما زالت في أيامها الأولى تُوسم **`pending`**, وليس `فاشلة` أو `0`.

### 3. الملاحظة المرصودة ≠ فرضية السبب (`Findings Are Observed, Causes Are Hypotheses`)
- **`Observed Finding`:** حقيقة يمكن الإشارة إليها بموقعها (`source`, `url`, `captured_at`, رقم محدد) ومقارنتها بمعيار موثّق.
- **`Cause Hypothesis`:** أي تفسير لسبب صعود أو هبوط الرقم (لماذا حقق الريل `74K` مقابل `11K`؟). يُصاغ بصيغة *"متسق مع..."* أو *"يحتاج تحققاً بـ..."* مع ذكر **الدليل المطلوب لحسمه** (مثلاً: `3s view / hold rate`, `CTR`, أو مقارنة تنفيذين لنفس الزاوية).
- **منع القفزات السببية (`No Causal Leaps` — من `growth-operating-review`):** التزامن الزمني أو وجود إعلان نشط أو عدد مشاهدات عالٍ لا يثبت السببية أو الربحية. افصل دائماً بين: **مشكلة قياس/جودة بيانات**، **تغيّر مزيج المحتوى**، **تفاوت مؤقت**، **خطأ تنفيذ**، أو **سبب مجهول**.

### 4. قمع التشخيص ومراجعة الكرييتف الشهرية (مرجع منطقي لـ `Wave 2B`)
- **قمع التشخيص (`Diagnostic Funnel` — مستوحى من `hook-system`):**
  - `Stop` (`3s / Thumbstop` ضعيف) ← المشكلة غالباً في اللقطة الافتتاحية/النص.
  - `Stay` (`Hold Rate` ضعيف) ← المشكلة في الجسر (`On-Ramp`) بعد أول 3 ثوانٍ.
  - `Click / Ask` (`CTR` أو رسائل ضعيفة) ← المشكلة في وضوح العرض/السعر أو الـ `CTA`.
  - `Convert` (رسائل بدون بيع/زيارة) ← المشكلة في الاحتكاك بعد الضغط (رد `DM`/تليفون، توفر المقاس، ساعات العمل، أو تطابق العرض).
- **مراجعة الكرييتف الشهرية (`Monthly Retro` — مستوحى من `creative-roadmap`):** قيّم **الفكرة/الزاوية (`Concept`)** لا الفيديو الواحد فقط؛ وافصل بين `Winners`، `Losers`، و`Metric Wins` (فيديو حقق مؤشر واحد قوي لكنه ناقص إشارة التحويل).

### 5. تشخيص الإعلانات الممولة وضبط الميزانية (`Paid Ads Diagnostics` — مكيّف من `meta-decision-system` و`ads-incrementality-check`)
عند توفر أرقام حملة ممولة من العميل (مع منع أي تعديل مباشر على الإعلانات الحية بدون إذن بشري):
- **سقف عدد الإعلانات (`Ad-Count Ceiling`):**
  `الحد الأقصى للإعلانات = (الميزانية اليومية × 14) ÷ (2 × تكلفة الرسالة/الطلب المستهدفة)` — لمنع تشتيت الميزانية الصغيرة على إعلانات كثيرة بلا قراءة عادلة.
- **فصل الميزانية (`Testing ~20% / Scaling ~80%`):** لا تضع فكرة إعلانية جديدة مع إعلانات مثبتة داخل نفس الـ CBO لأن الفائز سيخنق الاختبار؛ خصّص **`~20%`** للاختبار و**`~80%`** للنسخ الفائزة فقط.
- **اختبار الأثر الحقيقي (`Incrementality Check`):** أرقام تحويلات المنصة (Meta) هي **"ادعاء المنصة"** وليست الدليل النهائي؛ قارنها دائماً بسجل الطلبات/الرسائل الفعلي عند العميل قبل رفع الميزانية. (أي قرار `Pause Test` يتطلب موافقة المالك الصريحة).

### 6. تحويل الأرقام إلى قرار محدود (`Decision States`)
كل نتيجة تنتهي بقرار واحد من: **`continue` | `iterate` | `investigate` | `pause` | `defer` | `stop`** — مربوطاً بالهدف المعلَن في `Campaign Contract` ومحدّداً بالمقايضة الواضحة.

## المخرجات (`Outputs`)
1. **ملخص صحة البيانات والنوافذ (`Data & Window Health Check`)**: ما هو `verified`، ما هو `pending`، وما هو `unavailable` (بما فيها حالة `ROAS`/`CAC`).
2. **جدول مقارنة الأداء (`Observed Metrics vs Comparator`)** مفصولاً حسب المنصة والزاوية ونوع المحتوى.
3. **جدول فصل الحقائق عن الفرضيات (`Observed Finding | Cause Hypothesis | Evidence Needed to Confirm | Diagnostic Stage`)**.
4. **قرارات الإجراء الموصى بها** (`continue / iterate / investigate / pause / stop`) + قائمة المدخلات المالية الناقصة من العميل.

## القيود والأدلة (`Evidence & Limitations Rules`)
- **ممنوع تماماً** حساب أو تقدير `ROAS` أو `CAC` أو `CVR` بلا نافذة إنفاق ومبيعات متطابقة ومؤكدة.
- لا تعتبر المشاهدات أو اللايكات مبيعات، ولا تعامل غياب البيانات (`null`) كـ `0`.
- قارن نفس المنصة ونفس النوع (`Paid` مع `Paid`، `Organic` مع `Organic`) وتجنب خلط الأعمار المختلفة للمنشورات بلا تنويه.
- التزم بقواعد الحوكمة الـ 8 وبمنع أي تعديل على ميزانيات أو إعلانات حية بدون إذن بشري منفصل.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم النتائج الموثّقة والفرضيات وقرارات `keep / kill / iterate` (بما فيها غير المحسومة `inconclusive`) إلى **`compound-learning`** لتوثيق الدرس في سجل التعلّم المؤرَّخ.

## المراجع الأصلية (`Sources`)
- [coreyhaines31/marketingskills — analytics/SKILL.md](https://github.com/coreyhaines31/marketingskills/blob/main/skills/analytics/SKILL.md)
- [JaredYin/growth-skills — growth-operating-review/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/growth-operating-review/SKILL.md)
- مراجع منطقية محلية (بانتظار هجرة `Wave 2B` من `Wing 3`): `ad-creative/hook-system` (`Diagnostic Funnel`) و`ad-creative/creative-roadmap` (`Monthly Creative Retro`).
