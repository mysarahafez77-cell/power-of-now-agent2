---
name: brand-management
description: Ongoing brand health tracking, cross-channel/branch consistency governance (FB/IG/TikTok/Maps/POS/Packaging/DM), Brand Architecture (Branded House vs House of Brands vs Endorsed/Hybrid), and Brand Extension evaluation for Egyptian Retail & F&B.
metadata:
  version: 1.0.0
  wave: wave-2b-2
  routing: conditional
  trigger_condition: "When auditing cross-channel brand consistency, Brand Architecture, or Brand Extension decisions"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/brand-management/SKILL.md
---

# Brand Management (Retail & F&B — B2C Egypt)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي حكم على سمعة البراند مبني على `< 5` نقاط `VoC` مستقلة يُوسم **`tentative`**.
>
> **فصل الملكية (`NAP`):** تدقيق وتوحيد الاسم والعنوان والرقم (**`NAP`**) و`Google Maps` مملوك حصرياً لمهارة **[`retail-and-store-growth`](../retail-and-store-growth/SKILL.md)**؛ تشير إليه `brand-management` كرابط فقط بدون تكرار الجدول.

> **`Scope note` (حدود عدم التداخل):** مهارتا **`positioning`** و**`marketing-strategy`** تعرّفان تموضع البراند ونبرته وشريحته السعرية **كلقطة تأسيسية** (`Point-in-Time Capture`). أما **`brand-management`** فهي الانضباط المستمر **بين المراجعات**: هل البراند واصل للناس فعلاً زي ما المخطط ليه؟ وهل هو متّسق عبر كل منصة وفرع ونقطة تماس؟ وهل قرار فتح فرع أو خط جديد/شريحة سعرية مختلفة يناسب اسمه الحالي أم يحتاج اسماً جديداً؟ *(تقرأ المخرجَين السابقين ولا تكررهما).*

## الوظيفة (Role)
حوكمة **صحة البراند واتساقه وهيكله** مع نمو المحل أو المطعم في مصر عبر كل القنوات (`Facebook / Instagram / TikTok / Google Maps / POS / Packaging / DM`)، واتخاذ قرارات التوسع (`Brand Architecture` و`Brand Extension`) قبل ما تشتيت الاسم يضر السمعة.

## المدخلات (`Inputs`)
- مخرجات `Wave 1`: **`positioning`**، **`marketing-strategy`** (`Brand Tier`, `Brand Values`, `Brand Voice`)، و**`customer-research`** (نبرة التعليقات والمراجعات).
- حزمة **`Evidence Package`**: بيانات `social_metrics` (الأسماء والبايو والأرقام لكل منصة)، `google_maps_data` (اسم الفرع، العنوان، التقييم، ساعات العمل)، `meta_ads`، `brand_dna.business_profile`، وعيّنات من بوستات/ريلز/كابشنات كل قناة.
- مدخلات العميل في `client_briefs` (خطط فتح فرع جديد، خط اقتصادي أو بريميوم جديد، أو تغليف جديد).

## المنهجية المدمجة والمتكيفة لمصر

### 1. متابعة صحة البراند (`Brand Health Tracking`)
تُفصل دائماً عن **أداء المبيعات قصير الأجل** (البراند ممكن مبيعاته تضعف مؤقتاً بسبب موقع أو تسعير مع إن صورته سليمة، والعكس صحيح):
- **الإشارات النوعية المتاحة من `Agent 1`:** اتجاه نبرة التعليقات والتقييمات (`customer-research`)، جودة لغة الغلاف والكابشن، وسرعة/أسلوب الرد في التعليقات.
- **الإشارات الكمية (إن توفرت):** دراسات وعي أو استطلاعات `Recall` / `NPS` — إن لم تتوفر تُوسم **`unavailable`** ولا تُستنتج من عدد المتابعين.

### 2. حوكمة الاتساق عبر القنوات والفروع (`Brand Governance & Consistency Audit`)
افحص **كل نقاط التماس الفعلية للعميل** وقارنها بالهوية المقصودة:
| نقطة التماس | ما نراجعه للاتساق |
|---|---|
| `Facebook / Instagram / TikTok` *(إن وُجدت)* | تطابق الاسم، البايو، رقم الهاتف، العنوان، أسلوب اللغة، جودة الصور، وخلوها من أخطاء إملائية أو نصوص AI مسرّبة |
| `Google Maps` | تطابق الاسم والعنوان والرقم (`NAP`) مع السوشيال + ساعات عمل حقيقية (لا `"Always open"` بلا تحقق) — أي تضارب عنوان أو رقم هاتف يُعرَض بصيغة **"للتحقق والتوحيد"** (قد يكون فرعاً ثانياً/قديماً أو خطاً منفصلاً للواتساب/الطلبات وليس خطأً مؤكداً) |
| `POS / داخل الفرع / التغليف` | مطابقة الشعار والألوان ونبرة السعر والشروط لما يظهر في الإعلانات والسوشيال |
| `DM / واتساب / التليفون` | نفس الوضوح والود في الرد (خصوصاً سياسة إظهار السعر والاستبدال أو التوصيل) |

*(إذا كان البراند يبيع عبر موزعين/فرنشايز مستقبلًا: تُطبَّق نفس قائمة التدقيق بصيغة قوالب معتمدة ومراجعة دورية بالصور من الفرع.)*

### 3. معمارية البراند (`Brand Architecture`)
عند وجود أكثر من خط منتجات أو شريحة سعرية (`Brand Tier`) أو فرع جديد:
- **`Branded House` (اسم واحد للكل):** كل الفروع أو الخطوط تحت نفس الاسم. **ميزته:** يوفر تكلفة بناء الوعي وينقل الثقة فوراً. **خطره:** صعب يجمع خط `Budget` وخط `Premium` تحت نفس الاسم بدون أن يسحب أحدهما صورة الآخر.
- **`House of Brands` (أسماء منفصلة):** كل شريحة أو فئة ببراند مستقل. **ميزته:** يعزل المخاطر ويسمح بتموضع مختلف. **خطره:** تكلفة تسويق وبناء وعي مضاعفة (كل براند يحتاج استراتيجية ومحتوى منفصلين).
- **`Endorsed / Hybrid` (خط فرعي مربوط بالأم — `"by [Brand]"`):** حل وسط ينقل جزءاً من الثقة مع هامش مرونة في السعر والشكل.

### 4. قرار التوسّع لخط أو فئة جديدة (`Brand Extension Decisions`)
قبل ما نطلق منتجاً/خطاً/فرعاً جديداً تحت نفس الاسم، اسأل **سؤالَين حاسمَين فقط**:
1. **إذن الخبرة (`Permission`):** هل العميل هيصدق إن نفس البراند ده شاطر في الفئة/الشريحة الجديدة؟
2. **مخاطرة التشويه (`Dilution Risk`):** حتى لو التوسع نجح تجارياً، هل هيبوّظ صورة البراند الأساسي (مثلاً: خط اقتصادي يضرب ثقة الخامة في الخط الأساسي)؟

### 5. التعافي بعد أي أزمة سمعة (`Post-Incident Recovery`)
لو حصلت موجة شكاوى أو مشكلة جودة: أظهر **الإصلاح الفعلي الملموس** قبل الرجوع لضخ المحتوى الإعلاني المعتاد، وراقب تعافي نبرة التعليقات والمراجعات بمرور الوقت.

## المخرجات (`Outputs`)
1. **جدول تدقيق اتساق البراند (`Cross-Touchpoint Consistency Audit`)** مع تحديد الانحرافات الفعلية (`verified`) وما تعذّر فحصه (`unavailable` مثل `POS/Packaging` بلا صور).
2. **بطاقة صحة البراند** (مفصولة صراحةً عن مبيعات الأسبوع).
3. **قرار/توصية `Brand Architecture` أو `Brand Extension`** عند التخطيط لفرع/خط/شريحة سعرية جديدة (مع 2–3 بدائل بالمقايضة الواضحة).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تكرر عمل `positioning` أو `marketing-strategy`** — أشر إلى مخرجاتهما فقط.
- أي نقطة تماس لم نرَ صورها الفعلية (مثل تغليف المطعم أو لافتة الكاشير أو رسائل الخاص) تُوسم **`unavailable — يحتاج صور/عيّنة من العميل`**.
- **لا تفترض وجود `TikTok` أو موقع إلكتروني** عند تدقيق الاتساق.
- التزم بقواعد الحوكمة الـ 8 و`Human Approval` قبل أي تغيير في اسم أو هوية فرع/خط جديد.

## التسليم للمهارة التالية (`Handoff`)
تُسلّم ملاحظات الاتساق والقرار الهيكلي إلى **`production-brief`** (`Hygiene Checklist`) و**`retail-and-store-growth`** (لتوحيد حضور الفرع و`Maps` و`POS`).

## المراجع الأصلية (`Sources`)
- [sushpadhye6789/retail-marketing-skills — brand-management/SKILL.md](https://github.com/sushpadhye6789/retail-marketing-skills/blob/main/skills/brand-management/SKILL.md)
