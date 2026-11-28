---
name: free-model-fallback
description: "Keep working when Claude's usage limit or tokens run out: hand light tasks to free models (a local Ollama model, the free Gemini API key tier, Google Antigravity's free tier, or the free ChatGPT app) without new costs, then let Claude check the short result. Use for «نفد التوكن»، «وصلت للحد»، «بديل مجاني»، «نموذج محلي»، usage limit reached, out of tokens, free model fallback, offload to a local model. | التحويل إلى نماذج مجانية عند نفاد الحصة."
license: Apache-2.0
metadata:
  author: "Mudabbir | مُدبِّر — mudabbirai.com"
  version: "1.0.0"
---

# البديل المجاني عند نفاد الحصة | Free-model fallback

**القاعدة:** لا تكلفة جديدة. النموذج المجاني يقرأ الطويل ويُخرج خلاصة قصيرة بصيغة ثابتة، وClaude (أو أنت) يقرأ الخلاصة فقط ويتحقق منها بالعيّنة.

> الحدود والأسماء أدناه موثقة في 29 نوفمبر 2026 من صفحات المزوّدين، وهي تتغير. تحقّق منها من المصدر الرسمي قبل الاعتماد (⚠).

## 1. اختر الأداة حسب حساسية البيانات

| الأداة | التكلفة | البيانات المسموحة | أفضل استخدام |
|---|---|---|---|
| **Ollama محلي** (ollama.com) | مجاني بالكامل، يعمل بلا إنترنت | كل البيانات، لأنها لا تغادر جهازك | تلخيص، تصنيف، استخراج جداول من نص |
| **مفتاح Gemini API المجاني** (Google AI Studio) | الطبقة غير المدفوعة: 250 طلبًا يوميًّا و10 في الدقيقة، على نموذج Flash فقط (صفحة حصص Gemini CLI) | غير الحساسة فقط | تلخيص مستند طويل، مسودات، مراجعة ثانية |
| **Google Antigravity** (antigravity.google) | طبقة مجانية بحساب Google شخصي | غير الحساسة فقط | وكيل برمجي بديل، ومراجع من عائلة مختلفة |
| **تطبيق ChatGPT المجاني** | مجاني بحدود | غير الحساسة فقط | مسودة، شرح، رأي ثانٍ بالنسخ واللصق |

⚠ تسجيل الدخول المجاني بحساب Google في Gemini CLI توقف للأفراد في يونيو 2026، وحلّ محله Antigravity. مفتاح API المجاني ما زال يعمل بالحدود أعلاه. تحقّق قبل الاعتماد.

مبدأ الاختيار: لكل نوع مهمة أداة واحدة محددة مسبقًا. لا تجرّب أداة ثانية للمهمة نفسها إلا إذا فشلت الأولى. وإن نفدت حصة مجانية فانتقل إلى أداة مجانية أخرى أو توقّف، ولا تشترِ رصيدًا.

## 2. ما يُفوَّض وما لا يُفوَّض
- **يصلح للتفويض:** تلخيص ملف أو بريد طويل، استخراج جدول من نص، تصنيف رسائل، مسودة ترجمة أولى، تنظيف بيانات، عدّ وفرز، مسودات بدائل.
- **لا يُفوَّض أبدًا:** القرار النهائي، الأرقام المالية المعتمدة والمطابقات، المراسلات الرسمية، المراجع الأكاديمية، المراجعة النهائية قبل النشر.

## 3. طريقة التفويض
1. اطلب من النموذج المجاني خلاصة قصيرة بصيغة ثابتة (جدول أو JSON)، واحفظها في ملف.
2. Claude يقرأ ملف الخلاصة فقط، لا الأصل ولا مخرجات النموذج الطويلة.
3. **تحقّق بالعيّنة:** افحص 2–3 بنود من الخلاصة مقابل المصدر قبل البناء عليها.
4. إن احتاج التحقق قراءة الملف كله فالتفويض لا يوفّر شيئًا: نفّذ المهمة مباشرة.

## 4. أوامر جاهزة
- **Ollama:** ثبّته من ollama.com، ثم نزّل نموذجًا صغيرًا يدعم العربية ويناسب ذاكرة جهازك (نموذج 3–4 مليارات معامل لجهاز بذاكرة 8GB). الاستدعاء عبر الواجهة المحلية أوثق من الوضع التفاعلي:
  `curl -s localhost:11434/api/chat -d '{"model":"<model>","stream":false,"messages":[{"role":"user","content":"لخّص في 5 نقاط: ..."}]}'`
- **Gemini بمفتاح مجاني:** أنشئ مفتاحًا من Google AI Studio دون تفعيل الفوترة، وضعه في `GEMINI_API_KEY`، واستخدم Gemini CLI أو أي عميل يدعمه.
- **Antigravity:** ثبّته من موقعه الرسمي فقط، وشغّله على نسخة منفصلة من مشروعك (فرع أو مجلد)، لا على ملفاتك الأصلية.

## 5. قواعد الأمان
- **كاتب واحد:** أداة واحدة فقط تكتب في ملفات المشروع الأصلية. الأدوات الأخرى تعمل في مجلد منفصل وتسلّم ملفًا يُراجَع قبل نقله.
- لا تمنح أي أداة سحابية الوصول إلى بريدك أو ملفاتك المالية أو بيانات عملائك.
- لا تنسخ إعدادات Claude أو ذاكرته أو مهاراته الخاصة إلى أداة أخرى دون قرار واعٍ.
- لا تُفعّل الفوترة أو مفاتيح API المدفوعة من أجل «التجربة».

## English summary
When Claude's limit is reached, route light, non-final work to free tools chosen by data sensitivity: local Ollama for anything sensitive; the free Gemini API key tier (250 requests/day, Flash only, per Google's Gemini CLI quota page as of Nov 2026), Google Antigravity's free tier or the free ChatGPT app for non-sensitive work. Ask for a short fixed-format summary, read only that, spot-check 2–3 items against the source, and never delegate final decisions, approved figures, official letters, academic references or the final review. No new paid keys, credits or billing.

---
Made by **Mudabbir | مُدبِّر** — Arabic-first AI tools for training and management. https://mudabbirai.com
