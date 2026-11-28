---
name: pdf-to-markdown-first
description: "Convert any PDF, Word, Excel or PowerPoint file to Markdown with Microsoft's free MarkItDown before reading it, to save tokens. Use automatically whenever a document arrives or must be read; «اقرأ الملف»، read this PDF, summarise this document. | حوّل المستند إلى Markdown قبل قراءته."
license: Apache-2.0
metadata:
  author: "Mudabbir | مُدبِّر — mudabbirai.com"
  version: "1.0.0"
---


# التحويل إلى Markdown أولًا (MarkItDown)

الهدف: لا تُقرأ صفحات المستند كصور ولا يُلصق نصه كاملًا في السياق. حوّله إلى `.md` ثم اقرأ الجزء المطلوب فقط.

## الخطوات
1. ثبّت الأداة مرة في الجلسة (ثوانٍ):
   ```bash
   python3 -c "import markitdown" 2>/dev/null || pip install --break-system-packages -q 'markitdown[pdf,docx,xlsx,pptx]'
   ```
2. حوّل الملف إلى نسخة في مجلد العمل (لا تعدّل الأصل):
   ```bash
   mkdir -p md && markitdown "<الملف>" -o "md/<الاسم>.md"
   ```
3. افحص الحجم قبل القراءة: `wc -l -c md/<الاسم>.md`.
4. اقرأ بأقل قدر:
   - ابحث أولًا: `grep -n "<كلمة>" md/<الاسم>.md | head -20`.
   - اقرأ المقطع المطلوب فقط بالأسطر (offset/limit) لا الملف كله.
   - الملف القصير (أقل من ~300 سطر) يُقرأ كاملًا مرة واحدة.
5. احتفظ بملف `.md` لبقية الجلسة ولا تعِد التحويل.

## متى لا تكفي
- **ممسوح ضوئيًا:** إن خرج الملف فارغًا أو شبه فارغ (أقل من ~50 حرفًا للصفحة)، فهو صورة. اقرأ الصفحات المطلوبة فقط كصور (أداة القراءة مع pages) وقل ذلك للمستخدم في سطر.
- **الأرقام المالية والجداول المعقدة** (كشوف البنك، الفواتير، الرواتب): التحويل قد يخلط الأعمدة. استخرج منه، ثم طابق الإجماليات والأرقام الحرجة مع الأصل قبل أي اعتماد. لا تُبنَ مطابقة مالية على التحويل وحده.
- **التصميم والتخطيط والصور:** إن كان المطلوب شكل الصفحة لا نصها، فاعرض الصفحة كصورة.
- **ملف صغير موجود نصه في المحادثة أصلًا:** لا حاجة للتحويل.

## الإبلاغ
لا تشرح التحويل للمستخدم. اذكره فقط إن فشل أو كان الملف ممسوحًا.

---
Made by **Mudabbir | مُدبِّر** — Arabic-first AI tools for training and management. https://mudabbirai.com
