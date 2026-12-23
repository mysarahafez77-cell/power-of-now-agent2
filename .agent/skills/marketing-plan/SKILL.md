---
name: marketing-plan
description: Builds a lean, executable 90-day / 12-week AARRR marketing plan for small Egyptian Retail & F&B brands (adapted from retail-marketing-skills 13-section plan + JaredYin campaign-contract discipline), ready for T34 multi-campaign tracking without assuming unproven channels or invented budgets.
metadata:
  version: 1.0.0
  wave: wave-2b-1
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-plan/SKILL.md
    - https://github.com/JaredYin/growth-skills/blob/main/skills/campaign-planning/SKILL.md
---

# Marketing Plan (Retail & F&B — B2C Egypt)

## الوظيفة (Role)
تحويل مخرجات `Wave 1` و`Wave 2A` إلى **خطة عمل تنفيذية لمدة `90` يوماً (`Weeks 1–12`)** مرتّبة بمنهجية **`AARRR`** ومرنة لميزانية وفريق محل أو مطعم مصري صغير — مع إمكانية تجميد عقد حملة مفردة (`Campaign Contract`) جاهزة لربط `T34` / `public.brand_campaigns` مستقبلاً.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** و`missing_data_flags` من `Agent 1`.
- مخرجات `Wave 1`: **`customer-research`**, **`consumer-segmentation`**, **`competitive-intelligence`**, **`positioning`**, **`marketing-strategy`** (`Strategic Priorities`, `Brand Tier`, القنوات المثبتة), و**`opportunity-analysis`**.
- مخرجات `Wave 2A`: **`fnb-menu-engineering`** (للمطاعم فقط), **`content-calendar`**, و**`production-brief`**.
- مدخلات العميل المؤكدة في `client_briefs` (إن وُجدت: ميزانية، فريق، أهداف، طاقة تشغيل، `Food Cost %` أو هوامش، وقنوات الطلب الفعلية).

## المنهجية المدمجة والمتكيفة لمصر

### 1. المراحل الثلاث (`The Three Phases` — من `retail-marketing-skills`)
1. **`Phase 1 — INIT` (القراءة والفجوات):** اجمع بيانات `Agent 1` و`client_briefs`، واحصر الفجوات الحاكمة (`unavailable`) قبل اقتراح أي إنفاق.
2. **`Phase 2 — REVIEW` (مسودة وتأكيد مع المالك):** اعرض كل قسم للمراجعة والاعتماد البشري (`Approve / Adjust / Defer`)؛ **لا يُعتمد أي هدف أو ميزانية تلقائياً**.
3. **`Phase 3 — FINALIZE` (إصدار موثّق ومؤرَّخ):** جمّع النسخة النهائية برقم إصدار (`v1`, `v2`, ...) دون مسح النسخ المؤكدة السابقة.

### 2. هيكل الـ `13` قسماً المضغوط للسوق المصري (`13-Section Plan Structure`)
مأخوذ من `marketing-plan/SKILL.md` ومضغوط بحيث يخدم محل/مطعم مصري صغير (مش شركة SaaS بتمويل VC):
1. **`Executive Summary`:** 3 رهانات كبيرة + أولويات `90` يوماً + النتيجة المتوقعة (أو `unavailable` للأرقام المالية الناقصة).
2. **`Strategic Frame`:** الفئة، التموضع، الشرائح، صوت البراند، وفحص جودة السوق (`Size × Frequency`).
3. **`Current State`:** الفريق الحالي، القنوات المثبتة فعلاً، ما تم بالفعل، وما هو متعطّل (`gaps / hygiene`).
4. **`Acquisition`:** كيف يسمع العميل المحلي بالبراند لأول مرة (`Reels`, `TikTok` إن ثبت، `Google Maps`, إعلانات `Meta` عند توفر ميزانية).
5. **`Activation`:** أول تجربة تحويل فعلية (وضوح السعر والمقاس/المكونات، سرعة رد `DM`/التليفون، دقة رابط الطلب أو العنوان).
6. **`Retention`:** تكرار الزيارة أو الطلب (جودة التجربة، تذكير موسمي/ويك إند، متابعة شكاوى — بدون افتراض `Email Automation`).
7. **`Referral`:** ترشيح الصحاب والعائلة (`UGC` محلي، عروض شلة/مشاركة، تقييمات Google Maps حقيقية).
8. **`Revenue`:** هيكلة السعر والكومبو/الـ Add-ons أو باقات الملابس (مع بوابة الهوامش — `unavailable` لو التكلفة غير متوفرة).
9. **`90-Day Roadmap` (`Weeks 1–12`):**
   - `Weeks 1–2 (Unblock)`: قفل فجوات الثقة والبيانات والنظافة (`opening_hours`, أخطاء الغلاف/الكابشن، استكمال `client_briefs`).
   - `Weeks 3–4 (Foundation)`: تثبيت القالب الأسبوعي للمحتوى وسكريبت الرد في `DM`/التليفون واختبار عرض بطل واحد.
   - `Weeks 5–8 (Velocity)`: تكرار الصيغ الفائزة (`Content Atoms`) وربط الإعلانات بعد ثبوت التحقق والقياس.
   - `Weeks 9–12 (Compound)`: مراجعة الأداء، توثيق الدروس في `compound-learning`، وتحديد خطة الربع القادم.
10. **`Quarterly / 6–12 Month Outlook`:** معالم توسّع **مشروطة** بتوافر رأس المال والبيانات (بدل لغة جولات التمويل الاستثمارية).
11. **`Operating Stack` (`T34` Ready):** خريطة المهارات والقنوات المطلوبة + حقول ربط **`public.brand_campaigns`** (`campaign_id`, `status`, `dates`, `owner`, `parent_plan_version`).
12. **`Idea Bank` (`Now / Later / Skip`):** فصل ما سنفعله الآن عما نؤجله أو نرفضه صراحةً مع السبب.
13. **`Measurement, Simplified RACI & Open Decisions`:** مؤشر الشمال (`North-Star`)، جدول **`RACI` مبسّط (صاحب المحل / الفريق الميداني / الوكالة)**، وقائمة القرارات المعلّقة (`budget`, `margin`, `stock/capacity`).

### 3. تجميد عقد الحملة المفردة (`Freeze The Campaign Contract` — من `JaredYin`)
عند تخطيط أي حملة منفردة داخل الـ `90` يوماً، ثبّت:
- القرار والمالك، التواريخ المحدّدة، الشريحة وموقف الشراء، العرض وشروطه بالظبط، القناة ودورها (`Discovery / Proof / Conversion`)، نقطة الدخول (`Branch / Phone / DM / Verified Link`)، قاعدة التوقف أو التعديل (`Stop / Kill Criterion`)، وتاريخ مراجعة النتائج (`Postmortem`).
- **قاعدة منع المقاييس الوهمية:** عدد البوستات أو المتابعين ليس هدف الحملة النهائي؛ اربط كل نشاط بأقرب خطوة قيمة حقيقية متاحة (مكالمة / رسالة سعر جادة / زيارة فرع / طلب مسجّل).

### 4. جدول **`RACI` المبسّط** للسوق المصري
| النشاط | صاحب المحل (`Owner`) | فريق الفرع/التشغيل | الوكالة (`Power of Now`) |
|---|---|---|---|
| تأكيد الأسعار والهوامش والمخزون/`opening_hours` | **`A / R`** | `C` | `I` |
| صياغة الاستراتيجية والتقويم والموجزات (`Briefs`) | **`A`** | `I` | **`R`** |
| تصوير موبايل ميداني بالموقع | `A` | **`R`** (أو مع الوكالة) | `C` |
| الرد على `DM`/التليفون وتنفيذ الطلب/الفرع | `A` | **`R`** | `C` (سكريبت) |
| تحليل النتائج وتحديث سجل التعلّم | `I / A` | `C` | **`R`** |

## المخرجات (`Outputs`)
1. مسودة **خطة `90` يوماً (`Weeks 1–12`)** بصيغة الـ `13` قسماً المضغوطة (موسومة `v1 — draft_for_client_confirmation`).
2. **عقد حملة مفردة (`Campaign Contract`)** جاهز للربط مع `production-brief` و`public.brand_campaigns` (`T34`).
3. **جدول `RACI` مبسّط** + **قائمة القرارات المفتوحة (`Open Decisions`)** (الميزانية، الهوامش، القنوات غير المتحققة).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تفترض قنوات غير مثبتة:** ممنوع إدراج `Email Automation` أو `Online Store` أو تطبيقات توصيل (مثل `Talabat`) كمهام تنفيذية فعلية قبل التحقق من وجودها وموافقة العميل.
- **لا تخترع ميزانيات أو عوائد:** أي رقم ميزانية/مبيعات/`CAC`/`ROAS` غير وارد من العميل يُكتب **`unavailable — open decision`** (لا يُخمَّن).
- التزم بتوزيع `70 / 20 / 10` للجهد (الأولوية للأساس المثبت، ثم الخطوة التالية، ثم تجريب محدود) وبقدرة فريق المحل الصغير فعلاً.
- التزم بقواعد الحوكمة الـ 8 وبقاعدة `Human Approval` قبل أي إنفاق أو إطلاق.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم المراحل والمواعيد والـ `Campaign Contract` إلى التنفيذ الميداني (`content-calendar` + `production-brief`)، ثم تُراجَع مخرجاتها في **`performance-analysis`**.

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — marketing-plan/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/marketing-plan/SKILL.md)
- [JaredYin/growth-skills — campaign-planning/SKILL.md](https://github.com/JaredYin/growth-skills/blob/main/skills/campaign-planning/SKILL.md)
