# مهارات مُدبِّر المجانية | Mudabbir Free Skills

عشر مهارات وكلاء ذكاء اصطناعي (Agent Skills) مجانية ومفتوحة المصدر، بالعربية أولًا ثم الإنجليزية، من **مُدبِّر | Mudabbir**. نشرناها مساهمةً في نشر العلم والمعرفة، ولكي يستفيد منها الباحثون والمدربون وأصحاب المشاريع في العالم العربي.

> Ten free, open-source agent skills, Arabic first then English, by **Mudabbir**. Shared to spread knowledge and help researchers, trainers and builders in the Arab world.

## المهارات | The skills

| المهارة | ماذا تفعل | Skill |
|---|---|---|
| `claude-chatgpt-bridge` | مراجعة متقاطعة بين Claude وChatGPT: أحدهما يبني والآخر يراجع، ثم فرز كل ملاحظة قبل تطبيقها | Claude ↔ ChatGPT cross-review |
| `free-model-fallback` | تكمل عملك حين تنفد حصة Claude: تحويل المهام الخفيفة إلى نماذج مجانية (Ollama محلي، مفتاح Gemini المجاني، Antigravity، ChatGPT المجاني) بلا تكلفة جديدة | Keep working when tokens run out |
| `token-saver` | قواعد خفض استهلاك التوكن في البحث والقراءة والأوامر والردود دون التفريط في التحقق | Cut token use |
| `pdf-to-markdown-first` | تحويل PDF وWord وExcel وPowerPoint إلى Markdown بأداة MarkItDown المجانية قبل القراءة | Documents to Markdown first |
| `idea-evaluator` | بطاقة تقييم صادقة لأي فكرة أو مشروع: أربعة معايير وحكم وأصغر نسخة أولى | Honest idea verdict |
| `academic-writing-studio` | استوديو البحث والكتابة الأكاديمية من اكتشاف الموضوع إلى التدقيق وتنظيم المراجع | Academic research & writing studio |
| `previous-studies-research` | البحث عن الدراسات السابقة والتحقق منها وتنظيمها في سجل Excel وتوظيفها في الرسالة | Previous studies for theses |
| `meeting-intelligence` | تحويل تسجيل أو محضر اجتماع إلى ملخص وقرارات ومهام | Meetings into decisions and tasks |
| `pmi-project-pack` | قوالب إدارة المشاريع (PMI/PMBOK) وفحص جاهزية المشروع | Project management templates |
| `arabic-web-content-studio` | محتوى المواقع والتطبيقات بالعربية أولًا: الاستراتيجية والنصوص وSEO والتحويل إلى منشورات | Arabic-first web content |

## التثبيت | Install

**في Claude (الويب أو التطبيق):**
1. من **Settings > Capabilities** فعّل تنفيذ الكود وإنشاء الملفات.
2. اضغط ملف المهارة: مجلدها مضغوطًا بـ ZIP (أو نزّل الملف الجاهز من صفحة Releases).
3. افتح **Customize > Skills**، ثم **«+» > Create skill > Upload a skill**، وارفع ملف ZIP.

**في Claude Code:** انسخ مجلد المهارة إلى `~/.claude/skills/` (لك وحدك) أو `.claude/skills/` داخل مشروعك.

**Other agents:** any tool that reads `SKILL.md` files (the open Agent Skills format) can load these folders.

## قواعد مشتركة في كل المهارات | Shared rules
- لا أرقام ولا مراجع ولا أسماء مخترعة؛ ما لم يُتحقق منه يُعلَّم «⚠ يحتاج تأكيد».
- لا نشر ولا إرسال ولا دفع باسمك دون إذنك.
- أدوات مجانية أولًا، ولا مفاتيح أو اشتراكات مدفوعة دون قرارك.
- No invented numbers, references or names; nothing is published, sent or paid in your name without your approval; free tools first.

## الترخيص | License
Apache License 2.0 — انظر `LICENSE` و`NOTICE`. يجوز الاستخدام والتعديل وإعادة التوزيع، بشرط الإبقاء على الترخيص وإشعار المصدر.

## عن مُدبِّر | About Mudabbir
أدوات وخدمات عربية للتدريب والإدارة بالذكاء الاصطناعي، تُبنى بالمراجعة البشرية. منتجاتنا المدفوعة وخدماتنا للمؤسسات على **https://mudabbirai.com**. للأسئلة والاقتراحات: info@mudabbirai.com أو صفحة Issues.

Arabic-first AI tools and services for training and management, built with human review. Paid products and services for organisations at **https://mudabbirai.com**.
