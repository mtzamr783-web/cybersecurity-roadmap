<div dir="rtl" align="right">

<h1 align="center">🐧 Linux Fundamentals</h1>
<p align="center"><b>أساسيات لينكس</b> · مسار Cyber Security 101</p>

## 📑 فهرس الوحدة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">#</th><th align="right" style="text-align:right">الغرفة</th><th align="right" style="text-align:right">الموضوعات بالترتيب</th></tr></thead>
<tbody>
<tr><td align="right" style="text-align:right">—</td><td align="right" style="text-align:right"><a href="#module-intro">مقدمة الوحدة</a></td><td align="right" style="text-align:right">تعريف لينكس وما تغطيه الوحدة</td></tr>
<tr><td align="right" style="text-align:right">1</td><td dir="ltr" align="left" style="text-align:left"><a href="#room-1">Linux Fundamentals Part 1</a></td><td align="right" style="text-align:right"><a href="#t1-1">1.1 ما هو لينكس وعلاقته بالأمن السيبراني</a><br><a href="#t1-2">1.2 الـ Terminal والأوامر</a><br><a href="#t1-3">1.3 أوامر أساسية: whoami و echo و cat</a><br><a href="#t1-4">1.4 التنقل في نظام الملفات: pwd و ls و cd</a><br><a href="#t1-5">1.5 البحث: find و grep</a><br><a href="#t1-6">1.6 ربط الأوامر وإعادة التوجيه</a><br><a href="#t1-7">1.7 الزاوية الأمنية: لينكس في عمل المحلل</a><br><a href="#cmds-1">🧾 جدول أوامر الغرفة</a></td></tr>
<tr><td align="right" style="text-align:right">2</td><td dir="ltr" align="left" style="text-align:left"><a href="#room-2">Linux Fundamentals Part 2</a></td><td align="right" style="text-align:right"><a href="#t2-1">2.1 الاتصال عن بعد: SSH</a><br><a href="#t2-2">2.2 هيكل الأدلة الشائعة</a><br><a href="#t2-3">2.3 المستخدمون والمجموعات والأذونات</a><br><a href="#t2-4">2.4 طلب المساعدة: help و man</a><br><a href="#t2-5">2.5 إدارة الملفات والمجلدات</a><br><a href="#t2-6">2.6 التبديل بين المستخدمين: su و sudo</a><br><a href="#t2-7">2.7 الزاوية الأمنية: SSH والمستخدمون والأذونات</a><br><a href="#cmds-2">🧾 جدول أوامر الغرفة</a></td></tr>
</tbody>
</table>

## <a id="module-intro"></a>🧭 مقدمة عن الوحدة

**لينكس (Linux)** نظام التشغيل الذي تعمل عليه أغلب الخوادم والبنية السحابية، ولذلك يحتاجه كل من يعمل في الأمن السيبراني. وتعلّمنا هذه الوحدة كيف نتعامل معه من سطر الأوامر خطوة بخطوة.

تتكون الوحدة من أربع غرف: ثلاث غرف لأساسيات لينكس، ثم غرفة الصندوق الغامض (Mystery Chest).

<a id="room-1"></a>
<table align="center" width="100%%"><tr><td align="center" style="text-align:center">

### 🚪 الغرفة 1: Linux Fundamentals Part 1 (أساسيات لينكس: الجزء الأول)

</td></tr></table>

تعرّفنا في هذه الغرفة على لينكس وعلاقته بالأمن السيبراني، ثم بدأنا نتعامل معه من الـ Terminal: معرفة المستخدم، والتنقل بين المجلدات، وقراءة الملفات، والبحث عنها وعن محتواها، وربط الأوامر ببعضها.

<h2 dir="ltr" align="left" style="text-align:left">📌 Concepts Covered</h2>

### <a id="t1-1"></a>1.1 ما هو لينكس وعلاقته بالأمن السيبراني

لينكس نظام تشغيل <b>مفتوح المصدر</b>. قلبه هو <b>النواة (Kernel)</b>، وتُضم إليها أدوات وبرامج لتصبح نسخة جاهزة تسمى <b>توزيعة (Distribution)</b>. ومن أشهر التوزيعات:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">التوزيعة</th><th align="center" style="text-align:center">ملاحظة</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center">Ubuntu</td><td align="center" style="text-align:center">الأشهر والأسهل للمبتدئين، وهي المستخدمة في هذه الغرفة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Debian</td><td align="center" style="text-align:center">الأساس الذي بُني عليه Ubuntu، وتشتهر بالاستقرار</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Kali</td><td align="center" style="text-align:center">مخصصة للاختراق الأخلاقي وتأتي بأدواته جاهزة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Red Hat</td><td align="center" style="text-align:center">شائعة في الشركات والخوادم</td></tr>
</tbody></table>

ومن مميزات لينكس أنه مجاني ومفتوح المصدر، وخفيف ومستقر، وقابل للتخصيص، وله نظام صلاحيات صارم، ومنتشر في الخوادم والسحابة والراوترات وأندرويد. ولذلك يرتبط بالأمن السيبراني من أكثر من جهة:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المجال</th><th align="center" style="text-align:center">دور لينكس</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">الدفاع</td><td align="center" style="text-align:center">تحليل السجلات والتحقيق على الخوادم، وأغلبها لينكس</td></tr>
<tr><td align="center" style="text-align:center">الاختراق الأخلاقي</td><td align="center" style="text-align:center">توزيعات مثل Kali تأتي بأدوات الفحص جاهزة</td></tr>
<tr><td align="center" style="text-align:center">السحابة والحاويات</td><td align="center" style="text-align:center">معظم البنية السحابية قائمة على لينكس</td></tr>
<tr><td align="center" style="text-align:center">الأتمتة</td><td align="center" style="text-align:center">السكربتات تُسرّع الفحص وتحليل الملفات الكبيرة</td></tr>
</tbody></table>

### <a id="t1-2"></a>1.2 الـ Terminal والأوامر

الـ Terminal واجهة نصية نكتب فيها الأوامر بدل الضغط بالفأرة. وهو أسرع وأدق، وكثير من الخوادم ليس لها واجهة رسومية أصلًا. ولذلك نستخدمه في هذه الغرفة بدل الواجهة الرسومية. عند فتحه يظهر سطر ينتظر أمرك يسمى <b>Prompt</b>، وشكله:

<div dir="ltr" align="left">

```text
user@hostname:~$
```

</div>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الجزء</th><th align="center" style="text-align:center">معناه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">user</code></td><td align="center" style="text-align:center">اسم المستخدم الحالي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">hostname</code></td><td align="center" style="text-align:center">اسم الجهاز</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">~</code></td><td align="center" style="text-align:center">المسار الحالي، وتعني مجلد المستخدم الرئيسي (Home)</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">$</code></td><td align="center" style="text-align:center">مستخدم عادي. وإذا ظهرت <code dir="ltr">#</code> فالمستخدم هو root صاحب أعلى صلاحية</td></tr>
</tbody></table>

<b>الأمر (Command)</b> تعليمة نكتبها فينفذها النظام، وله شكل ثابت: <code dir="ltr">command [options] [arguments]</code>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الجزء</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><b>Command</b></td><td align="center" style="text-align:center">ما نريد فعله</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><b>Option</b></td><td align="center" style="text-align:center">يعدّل طريقة عمل الأمر، ويبدأ بـ <code dir="ltr">-</code> أو <code dir="ltr">--</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><b>Argument</b></td><td align="center" style="text-align:center">ما يُنفَّذ عليه الأمر: ملف أو مجلد</td></tr>
</tbody></table>

ولينكس <b>حساس لحالة الأحرف</b>، فالاسم <code dir="ltr">File</code> يختلف عن <code dir="ltr">file</code>. ومن الاختصارات المفيدة:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الاختصار</th><th align="center" style="text-align:center">الاستخدام</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Tab</code></td><td align="center" style="text-align:center">إكمال أسماء الملفات والأوامر تلقائيًا</td></tr>
<tr><td align="center" style="text-align:center">السهم لأعلى</td><td align="center" style="text-align:center">استدعاء الأوامر السابقة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">clear</code></td><td align="center" style="text-align:center">مسح الشاشة</td></tr>
</tbody></table>

<h2 dir="ltr" align="left" style="text-align:left">🛠 Commands & Hands-on</h2>

### <a id="t1-3"></a>1.3 أوامر أساسية: whoami و echo و cat

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأمر</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">whoami</code></td><td align="center" style="text-align:center">يعرض <b>اسم المستخدم الحالي</b>، وهو أول سؤال نسأله عن أي جهاز نصل إليه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">echo</code></td><td align="center" style="text-align:center">يطبع النص الذي نعطيه له على الشاشة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cat &lt;file&gt;</code></td><td align="center" style="text-align:center">يعرض محتوى ملف أو أكثر، ويصلح للملفات القصيرة</td></tr>
</tbody></table>

الاقتباس المزدوج <code dir="ltr">" "</code> في <code dir="ltr">echo</code> يترجم المتغيرات مثل <code dir="ltr">$HOME</code>، أما الاقتباس المفرد <code dir="ltr">' '</code> فيطبعها كما هي.

### <a id="t1-4"></a>1.4 التنقل في نظام الملفات: pwd و ls و cd

نظام الملفات في لينكس <b>شجرة</b> جذرها <code dir="ltr">/</code>. ونحتاج دائمًا أن نعرف أين نقف وماذا حولنا وكيف ننتقل:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأمر</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">pwd</code></td><td align="center" style="text-align:center"><b>Print Working Directory</b>: يعرض المسار الحالي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ls</code></td><td align="center" style="text-align:center">يعرض محتويات المجلد الحالي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd &lt;path&gt;</code></td><td align="center" style="text-align:center"><b>Change Directory</b>: ينتقل إلى مجلد</td></tr>
</tbody></table>

<p align="center">
  <img src="images/linux-path-navigation.svg" width="820" alt="التنقل في نظام الملفات"><br>
  <sub>المسار النسبي يبدأ من مكانك الحالي، والمطلق يبدأ من الجذر</sub>
</p>

<b>المسار المطلق</b> يبدأ من الجذر <code dir="ltr">/</code> ويصلح من أي مكان. و<b>المسار النسبي</b> يبدأ من مكانك الحالي. وأهم خيارات <code dir="ltr">ls</code>:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الخيار</th><th align="center" style="text-align:center">معناه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-l</code></td><td align="center" style="text-align:center">عرض تفصيلي: النوع والأذونات والمالك والحجم والتاريخ</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-a</code></td><td align="center" style="text-align:center">إظهار <b>الملفات المخفية</b>، وأسماؤها تبدأ بنقطة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-h</code></td><td align="center" style="text-align:center">أحجام مقروءة مع <code dir="ltr">-l</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-R</code></td><td align="center" style="text-align:center">عرض المجلدات وما بداخلها تباعًا</td></tr>
</tbody></table>

وفي العرض التفصيلي يدل الحرف الأول على النوع: <code dir="ltr">-</code> ملف، و<code dir="ltr">d</code> مجلد. وخيارات الانتقال:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأمر</th><th align="center" style="text-align:center">يذهب إلى</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd &lt;path&gt;</code></td><td align="center" style="text-align:center">المسار المحدد، مطلقًا كان أم نسبيًا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd ..</code></td><td align="center" style="text-align:center">المجلد الأب، أي مستوى للأعلى</td></tr>
<tr><td align="center" style="text-align:center"><code dir="ltr">cd ~</code> أو <code dir="ltr">cd</code></td><td align="center" style="text-align:center">مجلد المستخدم الرئيسي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd -</code></td><td align="center" style="text-align:center">المجلد الذي كنا فيه قبل الأخير</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd /</code></td><td align="center" style="text-align:center">الجذر</td></tr>
</tbody></table>

### <a id="t1-5"></a>1.5 البحث: find و grep

<b><code dir="ltr">find</code></b> يبحث عن الملفات والمجلدات بـ <b>أسمائها وخصائصها</b>، وصيغته: <code dir="ltr">find &lt;where&gt; &lt;condition&gt;</code>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الخيار</th><th align="center" style="text-align:center">معناه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-name</code></td><td align="center" style="text-align:center">الاسم، مع التفريق بين الحروف الكبيرة والصغيرة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-iname</code></td><td align="center" style="text-align:center">الاسم دون التفريق بين الحروف</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-type f</code></td><td align="center" style="text-align:center">ملفات فقط</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-type d</code></td><td align="center" style="text-align:center">مجلدات فقط</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-mtime -1</code></td><td align="center" style="text-align:center">ما عُدِّل خلال آخر يوم</td></tr>
</tbody></table>

والرمز <code dir="ltr">*</code> يطابق <b>أي عدد من الأحرف</b>، فالنمط <code dir="ltr">*.txt</code> يعني كل ما ينتهي بـ <code dir="ltr">.txt</code>. وعند البحث في مسار واسع تظهر رسائل <code dir="ltr">Permission denied</code> كثيرة، ونخفيها بإضافة <code dir="ltr">2&gt;/dev/null</code> في آخر الأمر.

أما <b><code dir="ltr">grep</code></b> فيبحث عن <b>نص داخل الملف</b> ويعرض الأسطر التي تحتويه، وصيغته: <code dir="ltr">grep [options] "text" &lt;file&gt;</code>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الخيار</th><th align="center" style="text-align:center">معناه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-i</code></td><td align="center" style="text-align:center">تجاهل حالة الأحرف</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-n</code></td><td align="center" style="text-align:center">إظهار رقم السطر</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-v</code></td><td align="center" style="text-align:center">عكس البحث: الأسطر التي <b>لا</b> تحتوي النص</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-c</code></td><td align="center" style="text-align:center">عدّ الأسطر المطابقة فقط</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">-r</code></td><td align="center" style="text-align:center">البحث داخل كل ملفات مجلد</td></tr>
</tbody></table>

### <a id="t1-6"></a>1.6 ربط الأوامر وإعادة التوجيه

كل أمر في لينكس <b>صغير ومتخصص</b>، ثم نجمع الأوامر معًا. <b>الأنبوب (Pipe)</b> الرمز <code dir="ltr">|</code> يأخذ <b>مخرج الأمر الأول</b> ويجعله <b>مدخلًا للأمر الثاني</b>. و<b>إعادة التوجيه (Redirection)</b> تغيّر مكان المخرج أو المدخل بدل الشاشة.

<p align="center">
  <img src="images/linux-pipes-redirection.svg" width="820" alt="الأنبوب وإعادة التوجيه والتسلسل"><br>
  <sub>الأنبوب يمرر المخرج لأمر آخر، وإعادة التوجيه تحفظه في ملف، و&& يربط تنفيذ الأوامر</sub>
</p>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الرمز</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">|</code></td><td align="center" style="text-align:center">يمرر مخرج أمر كمدخل لأمر آخر</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">&gt;</code></td><td align="center" style="text-align:center">يكتب المخرج في ملف و<b>يستبدل</b> محتواه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">&gt;&gt;</code></td><td align="center" style="text-align:center">يكتب المخرج <b>في نهاية</b> الملف دون مسح ما فيه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">&lt;</code></td><td align="center" style="text-align:center">يعطي الأمر محتوى ملف كمدخل</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">2&gt;</code></td><td align="center" style="text-align:center">يوجّه رسائل <b>الأخطاء</b> فقط</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">&amp;&amp;</code></td><td align="center" style="text-align:center">ينفذ الأمر الثاني <b>فقط إذا نجح الأول</b></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">&amp;</code></td><td align="center" style="text-align:center">يشغّل الأمر <b>في الخلفية</b> ويعيد لك الـ Terminal فورًا</td></tr>
</tbody></table>

ومن الأوامر التي تُربط بالأنبوب كثيرًا: <code dir="ltr">wc -l</code> لعدّ الأسطر، و<code dir="ltr">sort</code> للترتيب، و<code dir="ltr">uniq -c</code> لعدّ التكرار.

### <a id="t1-7"></a>1.7 الزاوية الأمنية: لينكس في عمل المحلل

أهم فائدة لهذه الأوامر في الدفاع هي <b>تحليل السجلات</b>. ومسار سجل الدخول على Ubuntu هو:

<div dir="ltr" align="left">

```text
/var/log/auth.log
```

</div>

ومنه نستخرج ما نريد بالأوامر التالية:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">سؤال المحلل</th><th align="center" style="text-align:center">الأمر</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">كم محاولة دخول فاشلة؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">grep -c "Failed password" auth.log</code></td></tr>
<tr><td align="center" style="text-align:center">هل دخل أحد بنجاح؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">grep "Accepted" auth.log</code></td></tr>
<tr><td align="center" style="text-align:center">من أي عناوين جاءت المحاولات؟ ومن أكثر؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">grep "Failed password" auth.log | grep -o "from [0-9.]*" | sort | uniq -c | sort -rn</code></td></tr>
<tr><td align="center" style="text-align:center">ما الملفات التي تغيّرت اليوم؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">find /var/www -type f -mtime -1</code></td></tr>
<tr><td align="center" style="text-align:center">كيف نحفظ الدليل دون مسح ما قبله؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">grep "Failed" auth.log &gt;&gt; evidence.txt</code></td></tr>
</tbody></table>

وللانتباه: الرمز <code dir="ltr">&gt;</code> الذي يستبدل المحتوى يستخدمه المهاجمون أيضًا لـ <b>مسح السجلات</b>، لذلك نحفظ نسخًا منها في مكان آخر. وأول سؤال عند الوصول إلى أي جهاز هو <code dir="ltr">whoami</code> لنعرف صلاحياتنا.

## <a id="cmds-1"></a>🧾 جدول أوامر الغرفة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">الأمر</th><th align="right" style="text-align:right">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="left" style="text-align:left"><code>whoami</code></td><td align="right" style="text-align:right">معرفة المستخدم الحالي</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>echo</code></td><td align="right" style="text-align:right">طباعة نص أو متغير</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>pwd</code></td><td align="right" style="text-align:right">عرض المسار الحالي</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>ls</code></td><td align="right" style="text-align:right">عرض محتويات المجلد</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>cd</code></td><td align="right" style="text-align:right">الانتقال بين المجلدات</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>cat</code></td><td align="right" style="text-align:right">عرض محتوى ملف</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>find</code></td><td align="right" style="text-align:right">البحث عن ملفات بالاسم أو النوع</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>grep</code></td><td align="right" style="text-align:right">البحث عن نص داخل الملفات</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>|</code></td><td align="right" style="text-align:right">تمرير مخرج أمر إلى أمر آخر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>wc -l</code></td><td align="right" style="text-align:right">عدّ الأسطر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>sort / uniq -c</code></td><td align="right" style="text-align:right">ترتيب النتائج وعدّ التكرار</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>&gt;</code></td><td align="right" style="text-align:right">كتابة المخرج في ملف مع الاستبدال</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>&gt;&gt;</code></td><td align="right" style="text-align:right">إضافة المخرج في نهاية ملف</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>&lt;</code></td><td align="right" style="text-align:right">إعطاء ملف كمدخل لأمر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>2&gt;/dev/null</code></td><td align="right" style="text-align:right">إخفاء رسائل الأخطاء</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>&amp;&amp;</code></td><td align="right" style="text-align:right">تنفيذ الثاني فقط عند نجاح الأول</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>&amp;</code></td><td align="right" style="text-align:right">تشغيل أمر في الخلفية</td></tr>
</tbody></table>

## 🛡 نصيحة للمحلل الأمني

اربط الأوامر الصغيرة بالأنبوب بدل الاعتماد على أمر واحد، وابنِ السلسلة خطوة خطوة وتأكد من مخرج كل خطوة قبل إضافة التالية. واحفظ أدلتك بـ <code dir="ltr">&gt;&gt;</code> لا <code dir="ltr">&gt;</code> حتى لا تمسح ما قبلها.

<a id="room-2"></a>
<table align="center" width="100%%"><tr><td align="center" style="text-align:center">

### 🚪 الغرفة 2: Linux Fundamentals Part 2 (أساسيات لينكس: الجزء الثاني)

</td></tr></table>

توسّع هذه الغرفة مهارات الغرفة الأولى، وتضيف الاتصال بجهاز بعيد، وإدارة الملفات، ومعرفة الأماكن المهمة في النظام، والأذونات، والتبديل بين المستخدمين. والتطبيق على آلة الموقع، ثم على جهاز VM خاص بي لتثبيت المعرفة.

<h2 dir="ltr" align="left" style="text-align:left">📌 Concepts Covered</h2>

### <a id="t2-1"></a>2.1 الاتصال عن بعد: SSH

<b>الوصول عن بعد</b> يعني التحكم في جهاز لينكس آخر من جهازك عبر الشبكة. ويتم ببروتوكول <b>SSH (Secure Shell)</b> الذي يشفّر الاتصال بين الجهازين، ويعمل افتراضيًا على المنفذ 22. وللاتصال نحتاج:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المطلوب</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">عنوان IP</td><td align="center" style="text-align:center">تحديد الجهاز البعيد</td></tr>
<tr><td align="center" style="text-align:center">اسم المستخدم</td><td align="center" style="text-align:center">الحساب الذي ندخل به</td></tr>
<tr><td align="center" style="text-align:center">كلمة المرور</td><td align="center" style="text-align:center">إثبات ملكية الحساب</td></tr>
</tbody></table>

والصيغة: <code dir="ltr">ssh &lt;username&gt;@&lt;ip-address&gt;</code>

<p align="center">
  <img src="images/linux-ssh-encrypted-connection.png" width="620" alt="اتصال SSH المشفر"><br>
  <sub>الرسالة تُشفَّر في الطريق عبر الإنترنت وتُفك عند الخادم</sub>
</p>

وفي TryHackMe نستخدم <b>AttackBox</b>، وهو جهاز يعمل من المتصفح، فندخل عليه الأمر للاتصال بالآلة المستهدفة وتنفيذ الأوامر عليها كأننا أمامها.

### <a id="t2-2"></a>2.2 هيكل الأدلة الشائعة

نظام الملفات شجرة قمتها الجذر <code dir="ltr">/</code>، وتتفرع منها أدلة لها وظائف ثابتة:

<p align="center">
  <img src="images/linux-common-directories.png" width="820" alt="الأدلة الشائعة في لينكس"><br>
  <sub>الأدلة الأربعة الأهم تحت الجذر</sub>
</p>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الدليل</th><th align="center" style="text-align:center">محتواه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">/etc</code></td><td align="center" style="text-align:center">ملفات إعدادات النظام والبرامج، مثل <code dir="ltr">passwd</code> و<code dir="ltr">shadow</code> و<code dir="ltr">sudoers</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">/var</code></td><td align="center" style="text-align:center">بيانات تتغير أثناء التشغيل، وفيه السجلات في <code dir="ltr">/var/log</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">/root</code></td><td align="center" style="text-align:center">المجلد الرئيسي للمستخدم root، وهو غير <code dir="ltr">/home</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">/tmp</code></td><td align="center" style="text-align:center">ملفات مؤقتة تُمسح عند إعادة التشغيل، ويستطيع أي مستخدم الكتابة فيه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">/home</code></td><td align="center" style="text-align:center">المجلدات الرئيسية للمستخدمين العاديين</td></tr>
</tbody></table>

### <a id="t2-3"></a>2.3 المستخدمون والمجموعات والأذونات

لا يستطيع كل مستخدم الوصول إلى كل مكان في النظام، والذي يتحكم في ذلك <b>الأذونات (Permissions)</b>. وللملف ثلاثة أنواع منها:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الإذن</th><th align="center" style="text-align:center">الرمز</th><th align="center" style="text-align:center">معناه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center">Read</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">r</code></td><td align="center" style="text-align:center">قراءة محتوى الملف</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Write</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">w</code></td><td align="center" style="text-align:center">تعديل الملف</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Execute</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">x</code></td><td align="center" style="text-align:center">تشغيل الملف كبرنامج، أو الدخول إلى المجلد</td></tr>
</tbody></table>

ولكل ملف <b>مالك واحد</b> فقط، ويمكن ربطه بـ <b>مجموعة (Group)</b> من المستخدمين بأذونات منفصلة عن المالك، ثم أذونات ثالثة لبقية المستخدمين. ونراها بالأمر <code dir="ltr">ls -l</code> في الخانات العشر الأولى:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الخانة</th><th align="center" style="text-align:center">معناها</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">الأولى</td><td align="center" style="text-align:center">نوع العنصر: <code dir="ltr">-</code> ملف، و<code dir="ltr">d</code> مجلد</td></tr>
<tr><td align="center" style="text-align:center">من الثانية إلى الرابعة</td><td align="center" style="text-align:center">أذونات <b>المالك</b></td></tr>
<tr><td align="center" style="text-align:center">من الخامسة إلى السابعة</td><td align="center" style="text-align:center">أذونات <b>المجموعة</b></td></tr>
<tr><td align="center" style="text-align:center">من الثامنة إلى العاشرة</td><td align="center" style="text-align:center">أذونات <b>بقية المستخدمين</b></td></tr>
</tbody></table>

<h2 dir="ltr" align="left" style="text-align:left">🛠 Commands & Hands-on</h2>

### <a id="t2-4"></a>2.4 طلب المساعدة: help و man

معظم الأوامر تقبل خيارات تغيّر ما تعرضه، مثل <code dir="ltr">ls</code> و<code dir="ltr">ls -la</code>. ولمعرفة الخيارات المتاحة لأي أمر:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الطريقة</th><th align="center" style="text-align:center">الاستخدام</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">&lt;command&gt; --help</code></td><td align="center" style="text-align:center">ملخص سريع للخيارات ووصف كل منها وطريقة الاستخدام</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">man &lt;command&gt;</code></td><td align="center" style="text-align:center">صفحة الدليل (man page) الكاملة للأمر، ونخرج منها بزر <code dir="ltr">q</code></td></tr>
</tbody></table>

### <a id="t2-5"></a>2.5 إدارة الملفات والمجلدات

في الجزء الأول تعلّمنا التنقل والقراءة والبحث. والآن نتعلم <b>إدارة</b> الملفات: إنشاءها ونسخها ونقلها وحذفها.

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأمر</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">touch &lt;file&gt;</code></td><td align="center" style="text-align:center">إنشاء ملف فارغ</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">mkdir &lt;dir&gt;</code></td><td align="center" style="text-align:center">إنشاء مجلد</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cp &lt;source&gt; &lt;destination&gt;</code></td><td align="center" style="text-align:center">نسخ ملف، وللمجلد نضيف <code dir="ltr">-r</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">mv &lt;source&gt; &lt;destination&gt;</code></td><td align="center" style="text-align:center">نقل ملف أو مجلد، أو <b>إعادة تسميته</b></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">rm &lt;file&gt;</code></td><td align="center" style="text-align:center">حذف ملف، وللمجلد نضيف <code dir="ltr">-r</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">echo "text" &gt; &lt;file&gt;</code></td><td align="center" style="text-align:center">إنشاء ملف بداخله نص</td></tr>
</tbody></table>

والحذف بـ <code dir="ltr">rm</code> نهائي ولا توجد سلة محذوفات، فنتأكد من الاسم قبل التنفيذ.

### <a id="t2-6"></a>2.6 التبديل بين المستخدمين: su و sudo

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأمر</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">su &lt;user&gt;</code></td><td align="center" style="text-align:center">التحول إلى مستخدم آخر بكلمة مروره، و<b>root</b> يتجاوز كلمة المرور</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">su -l &lt;user&gt;</code></td><td align="center" style="text-align:center">التحول مع تحميل بيئة المستخدم كأنه سجّل دخوله بنفسه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">sudo &lt;command&gt;</code></td><td align="center" style="text-align:center">تنفيذ أمر واحد بصلاحيات root لمن يُسمح لهم بذلك</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">exit</code></td><td align="center" style="text-align:center">العودة إلى المستخدم السابق</td></tr>
</tbody></table>

<p align="center">
  <img src="images/linux-su-requirements.png" width="560" alt="متطلبات الأمر su"><br>
  <sub>نحتاج اسم المستخدم الهدف وكلمة مروره، إلا إذا كنا root</sub>
</p>

<p align="center">
  <img src="images/linux-su-privilege-levels.png" width="480" alt="تدرج المستخدمين والصلاحيات"><br>
  <sub>الأعلى صلاحية يتحول إلى الأدنى، والأدنى لا يتحول إلى الأعلى</sub>
</p>

### <a id="t2-7"></a>2.7 الزاوية الأمنية: SSH والمستخدمون والأذونات

نفس سجل <code dir="ltr">/var/log/auth.log</code> يسجل نشاط SSH واستخدام <code dir="ltr">sudo</code>، وبه نراجع ما يحدث على الخادم:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">سؤال المحلل</th><th align="center" style="text-align:center">الأمر</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">ما نشاط اتصالات SSH؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">grep "sshd" /var/log/auth.log</code></td></tr>
<tr><td align="center" style="text-align:center">من استخدم sudo؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">grep "sudo" /var/log/auth.log</code></td></tr>
<tr><td align="center" style="text-align:center">ماذا يوجد في <code dir="ltr">/tmp</code>؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ls -la /tmp</code></td></tr>
<tr><td align="center" style="text-align:center">من يملك ملفًا حساسًا وما أذوناته؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ls -l /etc/shadow</code></td></tr>
<tr><td align="center" style="text-align:center">من يحق له استخدام sudo؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">sudo cat /etc/sudoers</code></td></tr>
</tbody></table>

وأخطر ما يُراقب هنا: كثرة محاولات الدخول الفاشلة عبر SSH لأنها تدل على تخمين كلمات المرور، وملفات مشبوهة في <code dir="ltr">/tmp</code> لأن أي مستخدم يكتب فيه، وأذونات واسعة على ملفات حساسة في <code dir="ltr">/etc</code>.

## <a id="cmds-2"></a>🧾 جدول أوامر الغرفة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">الأمر</th><th align="right" style="text-align:right">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="left" style="text-align:left"><code>ssh</code></td><td align="right" style="text-align:right">الاتصال بجهاز بعيد</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>--help</code></td><td align="right" style="text-align:right">عرض ملخص خيارات أمر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>man</code></td><td align="right" style="text-align:right">عرض صفحة الدليل لأمر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>touch</code></td><td align="right" style="text-align:right">إنشاء ملف فارغ</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>mkdir</code></td><td align="right" style="text-align:right">إنشاء مجلد</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>cp</code></td><td align="right" style="text-align:right">نسخ ملف أو مجلد</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>mv</code></td><td align="right" style="text-align:right">نقل أو إعادة تسمية</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>rm</code></td><td align="right" style="text-align:right">حذف ملف أو مجلد</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>echo "text" &gt; file</code></td><td align="right" style="text-align:right">إنشاء ملف بداخله نص</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>su</code></td><td align="right" style="text-align:right">التحول إلى مستخدم آخر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>sudo</code></td><td align="right" style="text-align:right">تنفيذ أمر بصلاحيات root</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>exit</code></td><td align="right" style="text-align:right">العودة إلى المستخدم السابق</td></tr>
</tbody></table>

## 🛡 نصيحة للمحلل الأمني

راجع <code dir="ltr">auth.log</code> دوريًا لاتصالات SSH واستخدام sudo، وتأكد أن الملفات الحساسة في <code dir="ltr">/etc</code> لا يكتب فيها إلا root، وانظر محتوى <code dir="ltr">/tmp</code> عند الاشتباه.

</div>