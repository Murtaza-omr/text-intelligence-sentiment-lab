# مختبر ذكاء النصوص والمشاعر | Text Intelligence & Sentiment Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة ذكاء اصطناعي | AI Engineering

## المعاينة الحية | Live preview
https://murtaza-omr.github.io/text-intelligence-sentiment-lab/

## الفكرة | Idea
أدوات تحليل المشاعر وتصنيف النصوص (مثل Lexalytics وMonkeyLearn وخدمات NLP الأمريكية/الأوروبية) نادرة بالعربية في الشرق الأوسط. هذا المختبر يحلّل مشاعر نصوصك العربية والإنجليزية حقيقياً في المتصفح، ويستخرج كلماتها المفتاحية، ويدرّب مصنّفاً على بياناتك أنت.

Sentiment-analysis and text-classification tools (like Lexalytics / MonkeyLearn and US/European NLP services) are rare in Arabic in the Middle East. This lab truly analyzes your Arabic & English texts in the browser, extracts their keywords, and trains a classifier on your own data.

## الميزات الحقيقية | Real features
- **مشاعر بمعجم شفاف عربي/إنجليزي** يفهم النفي (ليس جيداً / not good) والمكثّفات قبل الصفة وبعدها (very excellent / سريع جداً) واللواحق العربية (ومزعج، الممتاز، جيداً، سيئة) وألفاظ عراقية (زين، خوش، كلش، تعبان، مو خوش). كل كلمة مؤثرة تظهر في الجدول مع وزنها — لا صندوق أسود.
- **درجة مركّبة** بين ‎-1‎ و ‎+1‎: المجموع ÷ √(المجموع²+4)، فوق 0.15 إيجابي وتحت ‎-0.15‎ سلبي.
- **لوحة تحكم بارزة**: 8 مؤشرات محسوبة من نصوصك (عدد النصوص/الكلمات، متوسط المشاعر، نسب الإيجابي/السلبي، كلمات فريدة، تنوع معجمي، توزيع اللغات) + رسم أعمدة لمشاعر كل نص.
- **كلمات مفتاحية TF-IDF** حقيقية على مجموعتك مع استبعاد كلمات الوقف.
- **مصنّف Naive Bayes** تدرّبه على أمثلتك الموسومة (التصنيف | النص) بتنعيم لابلاس، مع دقة على اختبار محجوز (كل رابع مثال؛ وعند قلة الأمثلة إعادة تقييم على التدريب نفسه مُعلنة بصراحة كمتفائلة) ثم إعادة تدريب النموذج النهائي على كل الأمثلة، وتنبؤ باحتمالات softmax.
- رفع ملف ‎.txt/.csv‎، تصدير CSV/JSON، نسخ ملخص، سجل أحداث.
- **صابونة AI** داخل المشروع: كرة حمراء بعينين تتبعان المؤشر، تجيب عن المشروع وبياناتك الحالية محلياً، والأسئلة العامة عبر موقع صابونة — دون أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR بالكامل، تصميم زجاجي حديث وأنيميشن خفيف يعمل على الهاتف.

- **Transparent Arabic/English lexicon sentiment** with negation, intensifiers before/after the adjective, and Arabic clitics. Every influential word is listed with its weight.
- **Compound score** in [-1, +1]; **prominent dashboard** with 8 computed indicators + per-text bar chart.
- **Real TF-IDF keywords**; **Naive Bayes trainer** (Laplace smoothing, held-out accuracy, softmax probabilities).
- .txt/.csv upload, CSV/JSON export, copy summary, event log, in-project **Sabouna AI** assistant (no API key), full AR RTL / EN LTR.

## الصدق | Honesty
الدرجة معجمية شفافة وليست نموذجاً لغوياً ضخماً: قد تخطئ في السخرية والسياق المعقّد، وكل خطأ قابل للتفسير من جدول الكلمات المؤثرة. المصنّف يتعلم فقط من أمثلتك. نصوصك لا تُرسل إلى أي خادم (الأسئلة العامة لصابونة فقط تُرسل، دون بيانات المشروع المحلية).

The score is a transparent lexicon, not a large language model: sarcasm and complex context can fool it, and every mistake is explainable from the influential-words table. The classifier learns only from your examples. Your texts never leave your device.

## طريقة الاستخدام | How to use
1. ألصق نصوصاً في الصندوق (نص في كل سطر) أو ارفع ملفاً أو اضغط «مثال قابل للتعديل» — التحليل فوري أثناء الكتابة.
2. راقب لوحة التحكم والرسم والكلمات المفتاحية، وراجع جدول كل نص لترى الكلمات التي صنعت درجته.
3. لتدريب المصنّف: اكتب أمثلة موسومة `التصنيف | النص` (تصنيفان+، ويفضّل 6+ أمثلة لكل تصنيف) واضغط «درّب المصنّف».
4. اكتب نصاً جديداً في صندوق التنبؤ واضغط «صنّف النص» لترى احتمالات كل تصنيف.
5. صدّر CSV/JSON أو انسخ الملخص، واسأل صابونة AI (الكرة الحمراء) عن بياناتك.

1. Paste texts (one per line), upload a file, or press "Editable example" — analysis is live as you type.
2. Watch the dashboard, chart and keywords; check the per-text table for the words behind each score.
3. To train: write labeled examples `label | text` (2+ labels, ideally 6+ each) and press "Train classifier".
4. Type a new text in the predict box and press "Classify text" for per-label probabilities.
5. Export CSV/JSON or copy the summary, and ask Sabouna AI (the red ball) about your data.

## الاعتماد | Credit
المبرمج مرتضى / Programmer Mortada
