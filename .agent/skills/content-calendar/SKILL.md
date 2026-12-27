---
name: content-calendar
description: Shared Egyptian Retail & F&B social content calendar skill built from coreyhaines31/marketingskills social & local content-strategy principles — replaces blog/SEO defaults with Reels/TikTok/Carousels/Stories/FB Offers/Maps, mandatory per-post linkage, and Content Atoms repurposing.
metadata:
  version: 1.0.1
  wave: wave-2a
  routing: conditional
  trigger_condition: "When building weekly/monthly social calendars or 3-Phase Content Cards (Trigger -> Engagement -> Influence/Conversion)"
  domain: Retail & F&B (B2C — Egypt)
  sources:
    - https://github.com/coreyhaines31/marketingskills/blob/main/skills/social/SKILL.md
    - Local Agent 1 logical ref: Wing 3 content-strategy (Prioritizing Content Ideas & content-distribution.md — pending Wave 2B migration)
---

# Content Calendar (Retail & F&B — B2C Egypt)

> **حوكمة إلزامية (`VoC < 5` & `Fact vs. Inference`):** افصل بصرياً بين **حقيقة مرصودة من `Agent 1`** و**استنتاج `PoN`** و**`[Human Entry Required]`**. أي زاوية محتوى أو `Persona` مبنية على `< 5` نقاط `VoC` مستقلة تُوسم **`tentative`**.

## الوظيفة (Role)
بناء **تقويم محتوى أسبوعي أو شهري قابل للتنفيذ فعلاً لفرق المحلات والمطاعم الصغيرة في مصر** — مبني على أدلة `Agent 1` (أعلى صيغ أداءً، أسئلة الجمهور الفعلية، والعروض النشطة)، بدون إجبار العميل على كتابة مدونات (`Blogs`) أو تقليد معادلات `B2B/SEO`.

## المدخلات (`Inputs`)
- حزمة **`Evidence Package`** وخصوصاً:
  - `brand_dna.top_reels` (أعلى الفيديوهات مشاهدة + `angle_tag` + `visual_hook` / `spoken_hook`)
  - `brand_dna.offers_log` و`meta_ads` النشطة (العروض/الأسعار المتاحة حالياً)
  - `social_metrics` (**فقط المنصات المثبت وجودها** — لا تضع `TikTok` لحساب بلا صف TikTok موثق إلا كمقترح اختبار صريح!)
  - `google_maps_data` (ساعات العمل، الموقع، حالة التقييمات)
  - `brand_dna.raw_comments_sample` (أسئلة الجمهور الحقيقية لتحويلها لمحتوى)
- مخرجات `Wave 1`: **`consumer-segmentation`**, **`positioning`**, **`marketing-strategy`** (`Brand Voice`), **`opportunity-analysis`**.
- مخرج **`fnb-menu-engineering`** (للمطاعم فقط عند تفعيلها).

## المنهجية المتكيفة لواقع مصر (`Egypt Retail & F&B`)

### 1. قلب معادلة `60 / 30 / 10` (وداعاً لـ `Blogs / SEO`)
بدل معادلة المدونات (`60% searchable / 30% shareable / 10% experimental`) غير المناسبة لمطعم أو محل ملابس محلي، استخدم **توزيع القيمة المحلي المعتمد على القنوات القصيرة والسريعة**:
- **`50%` اكتشاف ووصول محلي (`Discovery / Reach`):** `Reels` / `TikTok` (إن وُجد أو قيد الاختبار) — كواليس وتصنيع/تلبيس، مشاهد سريعة، زوايا جاذبة للـ Feed.
- **`35%` ثقة وقرار شراء (`Trust / Conversion`):** `Carousels` *(وفق قالب الكاروسيل المرن `4–6` شرائح في `ad-creative §5`)* / `FB Native & Offers` / `Stories` / تحديثات **`Google Maps`** (سعر واضح، مقاسات/مكونات، عنوان وساعات عمل، ردود على الأسئلة المتكررة).
- **`15%` تجريب سريع (`Experimental`):** صيغ أو هوكات جديدة لاختبار زاوية أو مناسبة/موسم بتكلفة إنتاج منخفضة.
> **نافذة قياس النسبة:** توزيع **`50 / 35 / 15`** يُقاس على **خطة شهر كامل** (وليس عيّنة أسبوع واحد من `4–5` بوستات)، مع إلزام وجود **خانة تجريب (`Experimental`) واحدة على الأقل كل أسبوعين**.

### 2. أعمدة المحتوى (`Content Pillars` — 3 إلى 4 أعمدة فقط)
مستلهمة من `social/SKILL.md` ومضبوطة لـ `Retail & F&B`:
- اختار أعمدة مبنية على **أدلة البراند الفعلية** (مثال F&B: كواليس وتجهيز، عرض واضح وسعر، إثبات وجود/رأي عميل حقيقي، تفاعل محلي ومواسم؛ مثال Retail/Apparel: تلبيس ومقاسات فعلية، تفاصيل خامة وتقفيل، ستايل/تشكيلة الموسم وسعر واضح، زيارة الفرع وسياسة الاستبدال/الرد).
- **أولوية الأفكار** (مستوحاة من `content-strategy` مع استبدال `Search Potential` بـ `Local Buying Intent`):
  - `Customer Impact (40%)` + `Brand/Offer Fit (30%)` + `Local Buying Intent / Trigger (20%)` + `Ease of Phone Filming (10%)`.

### 3. تفتيت المحتوى (`Content Atoms` — تقليل ضغط التصوير)
مستوحى من `Create Once, Distribute Twice` و`Repurposing Workflow`:
- من **تصويرة رئيسية واحدة بالموبايل (جلسة قصيرة داخل الفرع/المطبخ)** استخرج **`4–6 Content Atoms`**:
  1. `1` Reel رئيسي (`9:16`، 15–35 ثانية)
  2. `2–3` Stories (استطلاع رأي، لقطة سريعة للسعر/المقاس، سؤال وجواب)
  3. `1` بوست/Carousel ثابت للفيسبوك أو إنستجرام (صور منتج + سعر ومعلومات واضحة)
  4. `1` تحديث `Google Maps` (صورة جديدة + عرض/مواعيد أو رابط الطلب) عند اللزوم.
- **لا ترهق فريقاً صغيراً بـ 7 تصويريات منفصلة في الأسبوع.**
- راعِ `Platform Half-Lives`: منشورات `Stories` يومية سريعة، `FB/IG` بوست ~يوم واحد، و`Reels/TikTok` تعيش أياماً–أسابيع (قابلة لإعادة التدوير مع تغيير الـ Hook).

### 4. قاعدة الربط الإلزامية لكل منشور (`Mandatory Post Row Schema`)
كل فكرة أو منشور داخل التقويم الأسبوعي/الشهري **يجب** أن يحتوي على الأعمدة التالية كلها صراحةً:

| اليوم / القناة | العمود والرسالة (`Pillar & Idea`) | `Persona / Segment` | `Trigger` | `Funnel Stage` | `Format` | `Goal & CTA` | `Measurement Note` | `Evidence / Asset Source` |
|---|---|---|---|---|---|---|---|---|

- قيم `Funnel Stage`: `Awareness` \| `Consideration` \| `Conversion` \| `Retention`.
- `Measurement Note`: المؤشر الحقيقي المتاح للبراند (مثلاً: مشاهدات Reel، رسائل `DM`/واتساب، تعليقات سعر/مقاس جادة، طلبات كود أو حفظ بوست) — بدون افتراض `ROAS` غير متاح.

## المخرجات (`Outputs`)
1. جدول **توزيع الأعمدة (`Content Pillars`)** مع نسبة كل عمود ودليله من بيانات `Agent 1`.
2. **التقويم الأسبوعي/الشهري** بكل الأعمدة الإلزامية الـ 9 (بدون خلايا فارغة).
3. **خطة `Content Atoms`** (جلسة تصوير واحدة ← عدد المخرجات الموزّعة).
4. **قائمة ملاحظات التحقق** (مثلاً: تأكيد سعر/مخزون قبل النشر، أو تأكيد ما إذا كان هناك حساب `TikTok` نشط قبل جدولة أي نشر عليه).

## القيود والأدلة (`Evidence & Limitations Rules`)
- **لا تفرض `Blogs`** أو خطط `SEO` طويلة على مطعم أو محل ملابس محلي بلا دليل طلب عليها.
- **لا تفترض وجود قناة غير مسحوبة** في `social_metrics`؛ إن اقترحت `TikTok` ضعه بوسم `experimental / channel-not-yet-active`.
- **لا وعود أو أسعار مخترعة:** استخدم فقط الأسعار/المكونات/المقاسات المثبتة في `Evidence Package` أو اكتب `[يُستكمل السعر من العميل]`.
- تجنّب **AI Tells** في الأفكار والكابشن (`مش X، ده Y`، `لا X ولا Y ولا Z`، أسئلة طعم تفاعل فارغة مثل `"رأيكم إيه؟"` أو `"موافقين؟"`، ورصّ الإيموجي كـ bullets).
- استخدم **وحدات القطاع الصحيحة فقط** (F&B ≠ Apparel/Retail).

## التسليم للمهارة التالية (`Handoff`)
تُسلّم الأفكار ذات الأولوية وأيام النشر وجلسة التصوير المجمّعة إلى **`production-brief`** لتحويل كل حملة/تصويرة إلى موجز تنفيذ موحّد و`Shot List` بالمصري.

## المراجع الأصلية (`Sources`)
- [coreyhaines31/marketingskills — social/SKILL.md (`Content Pillars`, `Calendar Structure`, `Repurposing`)](https://github.com/coreyhaines31/marketingskills/blob/main/skills/social/SKILL.md)
- المرجع المنطقي المحلي (مؤقت حتى هجرة `Wave 2B`): مهارة `Wing 3 / content-strategy` (`Prioritizing Content Ideas` و`content-distribution.md`).
