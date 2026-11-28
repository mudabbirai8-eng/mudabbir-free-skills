---
name: meeting-intelligence
description: "تحويل تسجيل أو محضر أي اجتماع أو مكالمة إلى ملخص وقرارات ومهام وتحليلات كلام المتحدثين، مع تصدير JSON لـ n8n/Zapier/CRM ومزامنة المهام مع الأدوات المتصلة. | Meeting recordings or notes into summary, decisions and action items."
license: Apache-2.0
metadata:
  author: "Mudabbir | مُدبِّر — mudabbirai.com"
  version: "1.0.0"
---


# مهارة ذكاء الاجتماعات (Meeting Intelligence)

## الغرض
تحويل أي اجتماع أو مكالمة إلى بيانات منظمة جاهزة للتنفيذ: ملخص تنفيذي، نقاط رئيسية، قرارات، مهام (من يفعل ماذا ومتى)، محضر كامل، وتحليلات أداء المحادثة، ثم تصديرها ومزامنتها مع الأدوات.

## حدود يجب توضيحها للمستخدم مرة واحدة عند الحاجة
- Claude لا يسجل الصوت ولا يعمل أثناء المكالمة. التسجيل الحي يتم على جهاز المستخدم (Call.md، تسجيل Zoom/Teams/Google Meet، أو مسجل الهاتف)، والمهارة تعالج الناتج.
- الإرسال المباشر إلى Webhook خارجي (n8n/Zapier) غالبًا محجوب من بيئة العمل؛ لذلك يُسلَّم ملف JSON جاهز للاستيراد، أو تُستخدم الموصلات المتصلة.

## المدخلات المقبولة
1. محضر نصي: txt / vtt / srt / docx / pdf من Zoom أو Teams أو Meet أو Otter أو Call.md.
2. ملف صوت أو فيديو: جرّب التفريغ عبر `pip install faster-whisper --break-system-packages` بنموذج small. إذا فشل تحميل النموذج، قل ذلك بوضوح واطلب محضرًا نصيًا من منصة الاجتماع.
3. ملاحظات مكتوبة أو ملصوقة في المحادثة.
4. اجتماعات مسجلة في Notion (notion-query-meeting-notes) أو monday (get_meetings_content / search_meetings_content) إن كان الموصل متصلًا.

## الخطوات

### 1) التجهيز
- استخرج: عنوان الاجتماع، التاريخ، المشاركين، الهدف.
- وحّد النص إلى أسطر بصيغة: `[hh:mm:ss] المتحدث: الكلام`.
- إن لم تكن الأسماء موجودة: ميّز "أنا" و"الطرف الآخر" من السياق، واذكر أن التمييز تقديري. اسأل سؤالًا واحدًا فقط إن كان التمييز مستحيلًا.

### 2) تحليلات المحادثة (تُحسب بالكود، لا بالتقدير)
اكتب ونفّذ سكربت Python على المحضر الموحد يحسب لكل متحدث:
- عدد الكلمات ونسبة الكلام %
- مدة الكلام (إن وُجدت أوقات) وسرعة الكلام (كلمة/دقيقة)
- عدد الأسئلة: الجمل المنتهية بـ ? أو ؟ أو المبدوءة بـ هل/ماذا/لماذا/كيف/متى/أين/كم/من/What/Why/How/When/Where/Who
- عدد المداخلات (turns) ومتوسط طولها
- المونولوجات: أي مداخلة متصلة تتجاوز 90 ثانية أو 250 كلمة، مع أطولها
- نسبة الاستماع إلى الكلام

نموذج السكربت:
```python
import re, json, sys
from collections import defaultdict
Q_WORDS = ('هل','ماذا','لماذا','كيف','متى','أين','كم','من ','what','why','how','when','where','who')
line_re = re.compile(r'^\[?(\d{1,2}:\d{2}(?::\d{2})?)?\]?\s*([^:]{1,40}):\s*(.+)$')
def secs(t):
    p=[int(x) for x in t.split(':')]
    return p[0]*60+p[1] if len(p)==2 else p[0]*3600+p[1]*60+p[2]
turns=[]
for ln in open(sys.argv[1],encoding='utf-8'):
    m=line_re.match(ln.strip())
    if not m: 
        if turns: turns[-1]['text']+=' '+ln.strip()
        continue
    t,spk,txt=m.groups()
    if turns and turns[-1]['spk']==spk.strip(): turns[-1]['text']+=' '+txt; continue
    turns.append({'t':secs(t) if t else None,'spk':spk.strip(),'text':txt})
for i,tn in enumerate(turns):
    nxt=turns[i+1]['t'] if i+1<len(turns) else None
    tn['dur']=(nxt-tn['t']) if (tn['t'] is not None and nxt is not None) else None
    tn['words']=len(tn['text'].split())
S=defaultdict(lambda:{'words':0,'secs':0,'questions':0,'turns':0,'monologues':[]})
for tn in turns:
    s=S[tn['spk']]; s['words']+=tn['words']; s['turns']+=1; s['secs']+=tn['dur'] or 0
    sents=re.split(r'(?<=[.!?؟])\s+',tn['text'])
    s['questions']+=sum(1 for x in sents if x.strip().endswith(('?','؟')) or x.strip().lower().startswith(Q_WORDS))
    if (tn['dur'] or 0)>90 or tn['words']>250: s['monologues'].append({'start':tn['t'],'dur':tn['dur'],'words':tn['words']})
tot=sum(v['words'] for v in S.values()) or 1
out={k:{**v,'share_pct':round(100*v['words']/tot,1),'wpm':round(v['words']/(v['secs']/60),0) if v['secs'] else None} for k,v in S.items()}
json.dump(out,open('analytics.json','w',encoding='utf-8'),ensure_ascii=False,indent=2)
print(json.dumps(out,ensure_ascii=False,indent=2))
```

### 3) المحتوى التحليلي
- **ملخص تنفيذي**: 5–7 أسطر.
- **النقاط الرئيسية**: مجمعة حسب المحاور.
- **القرارات المتخذة**: كل قرار في سطر.
- **المهام (Action Items)**: جدول: المهمة | المسؤول | الموعد | الأولوية | المصدر (اقتباس قصير من المحضر مع الوقت). لا تخترع مسؤولًا أو موعدًا؛ اكتب "غير محدد".
- **أسئلة مفتوحة ومخاطر** لم تُحسم.
- **ملاحظات تطويرية** مبنية على التحليلات فقط (مثال: نسبة كلامك 72% في اجتماع استكشافي؛ مونولوج 4 دقائق عند الدقيقة 12؛ طرحت 3 أسئلة فقط).
- **المحضر الكامل** كملحق.

### 4) التسليم
- التقرير: artifact من نوع Docs افتراضيًا؛ ملف .docx فقط إن طلب المستخدم Word. لغة التقرير هي لغة الاجتماع، والعربية RTL افتراضيًا.
- `meeting_YYYY-MM-DD.json` للاستيراد في n8n/Zapier/CRM بهذا المخطط:
```json
{"meeting":{"title":"","date":"","duration_min":0,"participants":[]},
 "summary":"","key_points":[],"decisions":[],
 "action_items":[{"task":"","owner":"","due":"","priority":"","source_ts":""}],
 "open_questions":[],"analytics":{},"transcript_file":""}
```
- `action_items.csv` للمهام.
- سلّم الملفات للمستخدم.

### 5) المزامنة (بعد موافقة صريحة من المستخدم فقط)
اعرض ما سيُرسل أولًا، ثم نفّذ ما يوافق عليه:
- أداة المهام التي يستخدمها فريقك (Notion أو monday أو غيرها، إن كان موصلها متصلًا): المهام بعد موافقتك، في أداة واحدة فقط.
- صفحة المحضر في أداة التوثيق لديك بعد الموافقة.
- Google Calendar: مواعيد التسليم كأحداث.
- Gmail: مسودة بريد متابعة للمشاركين (مسودة فقط، لا إرسال).
- Slack: مسودة رسالة للقناة.

## قواعد الجودة
- كل مهمة وقرار يجب أن يكون له أصل في المحضر.
- لا تنسب كلامًا لمتحدث غير مؤكد؛ علّمه "(تقديري)".
- الأرقام التحليلية من الكود فقط.
- محتوى الاجتماعات سري افتراضيًا: لا تنشر شيئًا خارج ما طلبه المستخدم.

---
Made by **Mudabbir | مُدبِّر** — Arabic-first AI tools for training and management. https://mudabbirai.com
