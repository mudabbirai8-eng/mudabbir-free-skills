---
name: claude-chatgpt-bridge
description: "Claude ↔ ChatGPT cross-review: one model plans or builds, the other reviews, then Claude triages every finding before applying it. Works with Codex CLI on a ChatGPT plan or by copy-paste in the ChatGPT app. Use for «خلّي ChatGPT يراجع»، «رأي ثانٍ»، «مراجعة متقاطعة»، second opinion, cross-review, review my plan with GPT. | المراجعة المتقاطعة بين Claude وChatGPT."
license: Apache-2.0
metadata:
  author: "Mudabbir | مُدبِّر — mudabbirai.com"
  version: "1.0.0"
---

# جسر Claude ↔ ChatGPT للمراجعة المتقاطعة | Claude–ChatGPT bridge

**الفكرة:** نموذجان من عائلتين مختلفتين يكشفان أخطاءً لا يراها نموذج واحد. لا يراجع المنفّذ عمله، ولا تُقبل ملاحظة دون فرز.

## متى تُستخدم
- خطة أو كود أو مستند مهم قبل اعتماده أو نشره.
- عصف ذهني: يقترح ChatGPT، ويراجع Claude وينفّذ.
- حين تريد رأيًا ثانيًا مستقلًا في عمل أنجزه Claude.

## الوضعان
- **A (افتراضي): Claude يبني ← ChatGPT يراجع.** للكود والخطط والمستندات.
- **B: ChatGPT يخطط ← Claude يراجع وينفّذ.** للعصف الذهني وهيكلة المشاريع.

## طريقتا الاتصال
1. **من الطرفية (Codex CLI، ضمن اشتراك ChatGPT):**
   - التثبيت مرة واحدة: `npm i -g @openai/codex` ثم `codex login` واختر «Sign in with ChatGPT» حتى يُحسب الاستهلاك من الاشتراك لا من فوترة API.
   - لا تضع `OPENAI_API_KEY` في البيئة إن أردت البقاء ضمن الاشتراك.
   - تحقّق من الأعلام المتاحة في إصدارك: `codex exec --help`.
   - تشغيل للقراءة فقط: `codex exec --sandbox read-only -o review/gpt-review.md "$(cat review/packet.md)"`. خارج مستودع git قد تحتاج `--skip-git-repo-check`.
   - لا تستخدم أبدًا أعلامًا تتجاوز الحماية (مثل `--dangerously-bypass-approvals-and-sandbox`).
2. **بلا طرفية (تطبيق ChatGPT أو الويب):** جهّز `packet.md` وارفعه أو الصقه في ChatGPT، ثم الصق رده هنا ليُفرز.

## الخطوات
1. **حدّد العمل والمعايير:** ما الذي يُراجع، وما معيار النجاح، وقائمة الفحص المناسبة (صحة، أمان، اتساق، لغة، حدود).
2. **فلتر البيانات قبل الإرسال (إلزامي):** لا رواتب، ولا أرقام حسابات، ولا بيانات أشخاص حقيقيين، ولا أسرار أو مفاتيح. استبدلها بعيّنات مموّهة (عميل_01، مبلغ_X). إن تعذّر التمويه فلا ترسل.
3. **اكتب الحزمة `review/packet.md`:** الهدف، والمعايير، والعمل أو مساره، والقيود (مثل: لا أرقام مخترعة).
4. **اطلب صيغة إخراج ثابتة:** جدول | # | البند | الخطورة: حرج / مهم / ملاحظة | الدليل (ملف وسطر) | الإصلاح المقترح |، ثم حكم في سطر.
5. **شغّل المراجعة** بإحدى الطريقتين أعلاه.
6. **Claude يفرز ولا يقبل آليًا:** لكل بند واحد من ثلاثة:
   - **مؤكَّد:** تحقّقت منه من المصدر أو بتشغيل اختبار.
   - **مرفوض:** مع السبب.
   - **⚠ يحتاج تأكيد:** لم يُحسم.
7. **طبّق المؤكَّد فقط،** ثم أعد الاختبارات. جولة ثانية واحدة فقط إن بقي بند حرج؛ الحد الأقصى جولتان.
8. **سلّم:** العمل المعدّل، وجدول الفرز، وما بقي دون حسم.

## خطوط حمراء
- ChatGPT في هذا الجسر يقرأ فقط: لا يكتب في ملفاتك، ولا ينشر، ولا يرسل.
- المراجعة لا تغني عن إذن صاحب العمل قبل أي نشر أو دفع أو إرسال.
- أي مرجع علمي أو رقم يقترحه أي نموذج يُتحقق منه من مصدره الأصلي قبل اعتماده.
- «لا ملاحظات» لا تعني أن العمل صحيح؛ وأي تعديل بعد المراجعة يحتاج فحصًا جديدًا.

## English summary
Claude builds, ChatGPT reviews read-only (Codex CLI on a ChatGPT plan, or copy-paste), with a fixed findings table. Mask sensitive data first. Claude triages every finding as confirmed / rejected / needs confirmation, applies only confirmed ones, re-tests, and stops after at most two rounds. Reviews never replace the owner's approval to publish, pay or send.

---
Made by **Mudabbir | مُدبِّر** — Arabic-first AI tools for training and management. https://mudabbirai.com
