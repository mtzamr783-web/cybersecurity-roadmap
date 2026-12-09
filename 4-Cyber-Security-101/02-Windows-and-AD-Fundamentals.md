<div dir="rtl" align="right">

<h1 align="center">🪟 Windows and AD Fundamentals</h1>
<p align="center"><b>أساسيات ويندوز والدليل النشط (Active Directory)</b> · مسار Cyber Security 101</p>

## 📑 فهرس الوحدة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">#</th><th align="right" style="text-align:right">الغرفة</th><th align="right" style="text-align:right">الموضوعات بالترتيب</th></tr></thead>
<tbody>
<tr><td align="right" style="text-align:right">—</td><td align="right" style="text-align:right"><a href="#module-intro">مقدمة الوحدة</a></td><td align="right" style="text-align:right">تعريف ويندوز وما تغطيه الوحدة</td></tr>
<tr><td align="right" style="text-align:right">1</td><td dir="ltr" align="left" style="text-align:left"><a href="#room-1">Windows Fundamentals Part 1</a></td><td align="right" style="text-align:right"><a href="#t1-1">1.1 ما هو ويندوز وإصداراته</a><br><a href="#t1-2">1.2 سطح المكتب وواجهة المستخدم الرسومية</a><br><a href="#t1-3">1.3 نظام الملفات NTFS</a><br><a href="#t1-4">1.4 مجلدات النظام ومتغيرات البيئة</a><br><a href="#t1-5">1.5 المستخدمون والحسابات</a><br><a href="#t1-6">1.6 الإعدادات ولوحة التحكم</a><br><a href="#t1-7">1.7 أدوات الإدارة: lusrmgr.msc ومدير المهام</a><br><a href="#t1-8">1.8 الزاوية الأمنية: ويندوز في عمل المحلل</a><br><a href="#cmds-1">🧾 جدول أوامر الغرفة</a></td></tr>
<tr><td align="right" style="text-align:right">2</td><td dir="ltr" align="left" style="text-align:left"><a href="#room-2">Windows Fundamentals Part 2</a></td><td align="right" style="text-align:right"><a href="#t2-1">2.1 تكوين النظام والإعدادات المتقدمة</a><br><a href="#t2-2">2.2 تغيير إعدادات UAC</a><br><a href="#t2-3">2.3 إدارة الحاسوب</a><br><a href="#t2-4">2.4 معلومات النظام</a><br><a href="#t2-5">2.5 مراقب الموارد</a><br><a href="#t2-6">2.6 موجه الأوامر</a><br><a href="#t2-7">2.7 محرر السجل</a><br><a href="#t2-8">2.8 الزاوية الأمنية: أين يترك المهاجم أثره</a><br><a href="#cmds-2">🧾 جدول أوامر الغرفة</a></td></tr>
<tr><td align="right" style="text-align:right">3</td><td dir="ltr" align="left" style="text-align:left"><a href="#room-3">Windows Fundamentals Part 3</a></td><td align="right" style="text-align:right"><a href="#t3-1">3.1 تحديثات ويندوز</a><br><a href="#t3-2">3.2 أمان ويندوز (Windows Security)</a><br><a href="#t3-3">3.3 الحماية من الفيروسات والتهديدات</a><br><a href="#t3-4">3.4 جدار الحماية وحماية الشبكة</a><br><a href="#t3-5">3.5 التحكم في التطبيق والمتصفح</a><br><a href="#t3-6">3.6 أمان الجهاز</a><br><a href="#t3-7">3.7 تشفير الأقراص BitLocker</a><br><a href="#t3-8">3.8 خدمة النسخ الظلي (Volume Shadow Copy)</a><br><a href="#t3-9">3.9 الزاوية الأمنية: الاستغلال بأدوات ويندوز نفسها</a><br><a href="#cmds-3">🧾 جدول أوامر الغرفة</a></td></tr>
</tbody>
</table>

## <a id="module-intro"></a>🧭 مقدمة عن الوحدة

**ويندوز (Windows)** نظام التشغيل الأكثر انتشارًا على أجهزة المستخدمين وفي الشركات، أما **Active Directory** فهي الخدمة التي تدير المستخدمين والأجهزة داخل شبكة الشركة. ويحتاج المحلل الأمني أن يفهم الاثنين: أين يحدث النشاط، وكيف تُدار البيئة. وتبدأ هذه الوحدة بأساسيات ويندوز وأدواته.

<a id="room-1"></a>
<table align="center" width="100%"><tr><td align="center" style="text-align:center">

### 🚪 الغرفة 1: Windows Fundamentals Part 1 (أساسيات ويندوز: الجزء الأول)

</td></tr></table>

تعرّفنا في هذه الغرفة على نظام ويندوز: إصداراته وواجهته، ونظام الملفات NTFS والمجلدات المهمة، والمستخدمين والصلاحيات، ثم أدوات الإعدادات والإدارة. والتطبيق على جهاز افتراضي يعمل بنظام Windows Server من الموقع.

<h2 dir="ltr" align="left" style="text-align:left">📌 Concepts Covered</h2>

### <a id="t1-1"></a>1.1 ما هو ويندوز وإصداراته

<b>ويندوز (Windows)</b> نظام تشغيل من شركة Microsoft، أي البرنامج الذي يدير عتاد الجهاز ويشغّل عليه بقية البرامج ويوفر واجهة نتعامل بها معه. وهو الأكثر انتشارًا على أجهزة المستخدمين وفي الشركات، ولذلك يحتاج المحلل الأمني أن يعرفه جيدًا. ويتكون النظام من:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المكوّن</th><th align="center" style="text-align:center">دوره</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">النواة (Kernel)</td><td align="center" style="text-align:center">تدير المعالج والذاكرة والعمليات</td></tr>
<tr><td align="center" style="text-align:center">برامج التشغيل (Drivers)</td><td align="center" style="text-align:center">تربط النظام بقطع العتاد</td></tr>
<tr><td align="center" style="text-align:center">الخدمات (Services)</td><td align="center" style="text-align:center">برامج تعمل في الخلفية لتقديم وظائف النظام</td></tr>
<tr><td align="center" style="text-align:center">نظام الملفات (File System)</td><td align="center" style="text-align:center">ينظم تخزين الملفات على القرص</td></tr>
<tr><td align="center" style="text-align:center">الواجهة الرسومية (GUI)</td><td align="center" style="text-align:center">ما نتعامل به بالفأرة والنوافذ</td></tr>
</tbody></table>

وأهم محطات تاريخه:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الإصدار</th><th align="center" style="text-align:center">السنة</th><th align="center" style="text-align:center">ملاحظة</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center">Windows 1.0</td><td dir="ltr" align="center" style="text-align:center">1985</td><td align="center" style="text-align:center">واجهة رسومية تعمل فوق MS-DOS</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Windows 95</td><td dir="ltr" align="center" style="text-align:center">1995</td><td align="center" style="text-align:center">ظهرت فيه قائمة ابدأ وشريط المهام</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Windows XP</td><td dir="ltr" align="center" style="text-align:center">2001</td><td align="center" style="text-align:center">بُني على نواة NT وانتشر سنوات طويلة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Windows 7</td><td dir="ltr" align="center" style="text-align:center">2009</td><td align="center" style="text-align:center">واسع الانتشار، وانتهى دعمه عام 2020</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Windows 10</td><td dir="ltr" align="center" style="text-align:center">2015</td><td align="center" style="text-align:center">واجهته قريبة من الآلة المستخدمة في الغرفة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">Windows 11</td><td dir="ltr" align="center" style="text-align:center">2021</td><td align="center" style="text-align:center">الإصدار الذي تلا Windows 10</td></tr>
</tbody></table>

وتوجد إصدارات <b>Windows Server</b> مخصصة للخوادم، وهي التي تُدار بها شبكات الشركات.

### <a id="t1-2"></a>1.2 سطح المكتب وواجهة المستخدم الرسومية

<b>الواجهة الرسومية (GUI)</b> هي ما نتعامل به مع ويندوز بالفأرة بدل كتابة الأوامر، وأول ما نراه هو <b>سطح المكتب (Desktop)</b>:

<p align="center">
  <img src="images/windows-desktop-components.png" width="820" alt="عناصر سطح المكتب"><br>
  <sub>عناصر سطح المكتب وشريط المهام</sub>
</p>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الرقم</th><th align="center" style="text-align:center">العنصر</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center">1</td><td align="center" style="text-align:center">سطح المكتب (Desktop)</td><td align="center" style="text-align:center">الخلفية والأيقونات والاختصارات وسلة المحذوفات</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">2</td><td align="center" style="text-align:center">زر ابدأ (Start)</td><td align="center" style="text-align:center">يفتح قائمة ابدأ</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">3</td><td align="center" style="text-align:center">مربع البحث (Search)</td><td align="center" style="text-align:center">البحث عن التطبيقات والملفات والإعدادات</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">4</td><td align="center" style="text-align:center">عرض المهام (Task View)</td><td align="center" style="text-align:center">عرض النوافذ المفتوحة والتبديل بينها</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">5</td><td align="center" style="text-align:center">شريط المهام (Taskbar)</td><td align="center" style="text-align:center">يعرض التطبيقات المثبتة والمفتوحة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">6</td><td align="center" style="text-align:center">أشرطة الأدوات (Toolbars)</td><td align="center" style="text-align:center">اختصارات إضافية على شريط المهام</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">7</td><td align="center" style="text-align:center">منطقة الإشعارات (Notification Area)</td><td align="center" style="text-align:center">الساعة والتاريخ وأيقونات الشبكة والصوت وبرامج الخلفية</td></tr>
</tbody></table>

و<b>قائمة ابدأ (Start Menu)</b> مدخلنا إلى التطبيقات والإعدادات، وتنقسم إلى ثلاثة أقسام:

<p align="center">
  <img src="images/windows-start-menu-sections.png" width="420" alt="أقسام قائمة ابدأ"><br>
  <sub>أقسام قائمة ابدأ الثلاثة</sub>
</p>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الرقم</th><th align="center" style="text-align:center">القسم</th><th align="center" style="text-align:center">محتواه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center">1</td><td align="center" style="text-align:center">الأزرار الجانبية</td><td align="center" style="text-align:center">حساب المستخدم والمستندات والصور والإعدادات والطاقة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">2</td><td align="center" style="text-align:center">قائمة التطبيقات</td><td align="center" style="text-align:center">كل البرامج مرتبة أبجديًا، والمضاف حديثًا في الأعلى</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">3</td><td align="center" style="text-align:center">البلاطات (Tiles)</td><td align="center" style="text-align:center">اختصارات مثبتة لأدوات مهمة مثل <code dir="ltr">Task Manager</code> و<code dir="ltr">Control Panel</code> و<code dir="ltr">Event Viewer</code></td></tr>
</tbody></table>

أما <b>قائمة السياق (Context Menu)</b> فتظهر بالنقر بزر الماوس الأيمن على أي عنصر، وتتغير محتوياتها بحسب العنصر:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">النقر على</th><th align="center" style="text-align:center">أهم ما يظهر</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">سطح المكتب</td><td align="center" style="text-align:center"><code dir="ltr">View</code> و<code dir="ltr">Sort by</code> و<code dir="ltr">Refresh</code> و<code dir="ltr">New</code> و<code dir="ltr">Display settings</code> و<code dir="ltr">Personalize</code></td></tr>
<tr><td align="center" style="text-align:center">شريط المهام</td><td align="center" style="text-align:center"><code dir="ltr">Toolbars</code> و<code dir="ltr">Search</code> و<code dir="ltr">Task View</code> و<code dir="ltr">Task Manager</code> و<code dir="ltr">Taskbar settings</code></td></tr>
<tr><td align="center" style="text-align:center">ملف أو مجلد</td><td align="center" style="text-align:center"><code dir="ltr">Open</code> و<code dir="ltr">Copy</code> و<code dir="ltr">Delete</code> و<code dir="ltr">Rename</code> و<code dir="ltr">Properties</code></td></tr>
</tbody></table>

### <a id="t1-3"></a>1.3 نظام الملفات NTFS

<b>نظام الملفات (File System)</b> هو الطريقة التي ينظم بها النظام تخزين الملفات على القرص. وأشهر أنظمة ويندوز FAT32 و exFAT و<b>NTFS (New Technology File System)</b>، وهو الأساسي في ويندوز الحديث ويتفوق على FAT بميزات:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الميزة</th><th align="center" style="text-align:center">معناها</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center">Journaling</td><td align="center" style="text-align:center">تسجيل التغييرات قبل تنفيذها فيسهل استرجاع النظام بعد انقطاع مفاجئ</td></tr>
<tr><td align="center" style="text-align:center">الأذونات (Permissions)</td><td align="center" style="text-align:center">تحديد من يقرأ الملف ومن يعدّله</td></tr>
<tr><td align="center" style="text-align:center">التشفير (EFS)</td><td align="center" style="text-align:center">تشفير ملفات المستخدم</td></tr>
<tr><td align="center" style="text-align:center">الضغط (Compression)</td><td align="center" style="text-align:center">ضغط الملفات لتوفير المساحة</td></tr>
<tr><td align="center" style="text-align:center">الحصص (Quotas)</td><td align="center" style="text-align:center">تحديد المساحة التي يستهلكها كل مستخدم</td></tr>
<tr><td align="center" style="text-align:center">الأحجام الكبيرة</td><td align="center" style="text-align:center">دعم أقراص وملفات كبيرة جدًا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">ADS</td><td align="center" style="text-align:center">مجاري البيانات البديلة، وسيأتي شرحها</td></tr>
</tbody></table>

ونتحكم في من يصل إلى كل ملف أو مجلد بـ<b>أذونات NTFS</b>، ونراها في <code dir="ltr">Properties</code> ثم تبويب <code dir="ltr">Security</code>. ومعانيها:

<p align="center">
  <img src="images/windows-ntfs-permissions-table.png" width="760" alt="أذونات NTFS"><br>
  <sub>أذونات NTFS ومعناها للملفات والمجلدات</sub>
</p>

والفرق المهم أن <code dir="ltr">List Folder Contents</code> للمجلدات فقط، وأن <code dir="ltr">Modify</code> يسمح بالحذف أيضًا، وأن <code dir="ltr">Full Control</code> يعطي كل شيء بما فيه تغيير الأذونات.

و<b>مجاري البيانات البديلة (ADS - Alternate Data Streams)</b> ميزة في NTFS تسمح لملف واحد بحمل أكثر من مجرى بيانات: المجرى الرئيسي الذي نراه، ومجارٍ أخرى مرتبطة بالملف نفسه لا تظهر في حجمه ولا في العرض العادي. وجدت أصلًا لتوافق الملفات مع أنظمة أخرى، لكن المهاجمين يستخدمونها لإخفاء البيانات، ولذلك نتعلم كشفها في الموضوع 1.8.

<p align="center">
  <img src="images/windows-ntfs-alternate-data-streams.svg" width="760" alt="مجاري البيانات البديلة"><br>
  <sub>الملف الواحد قد يحمل مجرى مخفيًا لا يعرضه File Explorer</sub>
</p>

### <a id="t1-4"></a>1.4 مجلدات النظام ومتغيرات البيئة

يُثبَّت ويندوز عادة على القرص <code dir="ltr">C:</code>، وأهم ما فيه:

<p align="center">
  <img src="images/windows-folder-structure.svg" width="820" alt="هيكل مجلدات ويندوز"><br>
  <sub>المجلدات الرئيسية على قرص النظام</sub>
</p>

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المجلد</th><th align="center" style="text-align:center">محتواه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">C:\Windows</code></td><td align="center" style="text-align:center">ملفات نظام التشغيل نفسه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">C:\Windows\System32</code></td><td align="center" style="text-align:center">أهم ملفات النظام من برامج ومكتبات (DLL) يعتمد عليها ويندوز، والعبث بها أو حذفها يعطّل النظام</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">C:\Users</code></td><td align="center" style="text-align:center">مجلد لكل مستخدم، وسيأتي في الموضوع التالي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">C:\Program Files</code></td><td align="center" style="text-align:center">البرامج المثبتة</td></tr>
</tbody></table>

و<b>متغيرات البيئة (Environment Variables)</b> أسماء تحمل قيمًا يحددها النظام، وتستعملها البرامج لتعرف أماكن الأشياء دون كتابة المسار كاملًا. وتُكتب بين علامتي <code dir="ltr">%</code>:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المتغير</th><th align="center" style="text-align:center">قيمته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">%windir%</code></td><td align="center" style="text-align:center">مسار مجلد ويندوز</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">%systemdrive%</code></td><td align="center" style="text-align:center">قرص النظام</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">%userprofile%</code></td><td align="center" style="text-align:center">المجلد الشخصي للمستخدم الحالي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">%temp%</code></td><td align="center" style="text-align:center">مجلد الملفات المؤقتة للمستخدم الحالي</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">%appdata%</code></td><td align="center" style="text-align:center">مجلد بيانات البرامج الخاصة بالمستخدم</td></tr>
</tbody></table>

وهي نوعان: <b>متغيرات النظام</b> تسري على كل المستخدمين، و<b>متغيرات المستخدم</b> تخص حسابًا واحدًا. ونكتب المتغير في شريط عنوان File Explorer للانتقال إلى مكانه مباشرة.

### <a id="t1-5"></a>1.5 المستخدمون والحسابات

يعمل كل شخص على ويندوز بـ<b>حساب مستخدم (User Account)</b> له اسم وكلمة مرور وصلاحيات. والحسابات المحلية محفوظة على الجهاز نفسه، ولها نوعان:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">النوع</th><th align="center" style="text-align:center">صلاحياته</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">مسؤول (Administrator)</td><td align="center" style="text-align:center">تثبيت البرامج وتغيير إعدادات النظام وإدارة المستخدمين، وصلاحيات واسعة على الملفات</td></tr>
<tr><td align="center" style="text-align:center">مستخدم عادي (Standard User)</td><td align="center" style="text-align:center">استخدام البرامج وتعديل ملفاته الشخصية، دون تغيير إعدادات النظام المشتركة</td></tr>
</tbody></table>

وتُجمع الحسابات في <b>مجموعات (Groups)</b>، وانتماء الحساب إلى مجموعة مثل <code dir="ltr">Administrators</code> يمنحه صلاحياتها. ولكل مستخدم <b>ملف تعريف (User Profile)</b>، وهو مجلد باسمه داخل <code dir="ltr">C:\Users</code> يحفظ فيه النظام إعداداته وملفاته، وينشأ عند أول تسجيل دخول له:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المجلد</th><th align="center" style="text-align:center">محتواه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Desktop</code></td><td align="center" style="text-align:center">ملفات سطح المكتب الخاص به</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Documents</code></td><td align="center" style="text-align:center">مستنداته</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Downloads</code></td><td align="center" style="text-align:center">ما نزّله من ملفات</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">AppData</code></td><td align="center" style="text-align:center">إعدادات البرامج وبياناتها، وهو مجلد مخفي</td></tr>
</tbody></table>

و<b>التحكم في حساب المستخدم (UAC - User Account Control)</b> يطلب تأكيدًا قبل أي إجراء يحتاج صلاحيات مسؤول، حتى لو كان الحساب مسؤولًا: فيظهر مربع يطلب الموافقة، وإن كان الحساب عاديًا طلب كلمة مرور مسؤول. وبذلك لا تغيّر البرامج النظام دون علم المستخدم.

<h2 dir="ltr" align="left" style="text-align:left">🛠 Commands & Hands-on</h2>

### <a id="t1-6"></a>1.6 الإعدادات ولوحة التحكم

لضبط الجهاز يوجد مكانان:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأداة</th><th align="center" style="text-align:center">طبيعتها</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Settings</code></td><td align="center" style="text-align:center">الواجهة الحديثة، مقسمة إلى أقسام كبيرة وأسهل في الوصول</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Control Panel</code></td><td align="center" style="text-align:center">الواجهة الأقدم، وفيها خيارات أكثر تفصيلًا لبعض إعدادات النظام</td></tr>
</tbody></table>

<p align="center">
  <img src="images/windows-settings-app.png" width="380" alt="تطبيق Settings"><br>
  <sub>أقسام تطبيق Settings</sub>
</p>

وأهم أقسام <code dir="ltr">Settings</code>: <code dir="ltr">System</code> و<code dir="ltr">Devices</code> و<code dir="ltr">Network &amp; Internet</code> و<code dir="ltr">Personalization</code> و<code dir="ltr">Apps</code> و<code dir="ltr">Accounts</code> و<code dir="ltr">Time &amp; Language</code> و<code dir="ltr">Privacy</code> و<code dir="ltr">Update &amp; Security</code> وغيرها.

<p align="center">
  <img src="images/windows-control-panel.png" width="640" alt="لوحة التحكم"><br>
  <sub>فئات لوحة التحكم</sub>
</p>

وتعرض <code dir="ltr">Control Panel</code> فئات: <code dir="ltr">System and Security</code> و<code dir="ltr">Network and Internet</code> و<code dir="ltr">Hardware</code> و<code dir="ltr">Programs</code> و<code dir="ltr">User Accounts</code> و<code dir="ltr">Appearance and Personalization</code> و<code dir="ltr">Clock and Region</code> و<code dir="ltr">Ease of Access</code>. ونفتحها بالبحث عن اسمها. وللوصول إلى ما سبق شرحه:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الهدف</th><th align="center" style="text-align:center">الطريقة</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">فتح مربع Run</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Win + R</code></td></tr>
<tr><td align="center" style="text-align:center">إعدادات الشاشة</td><td align="center" style="text-align:center">نقر أيمن على سطح المكتب ثم <code dir="ltr">Display settings</code></td></tr>
<tr><td align="center" style="text-align:center">إعدادات شريط المهام</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Settings</code> ← <code dir="ltr">Personalization</code> ← <code dir="ltr">Taskbar</code></td></tr>
<tr><td align="center" style="text-align:center">معرفة نظام ملفات القرص</td><td align="center" style="text-align:center"><code dir="ltr">This PC</code> ← نقر أيمن على <code dir="ltr">C:</code> ← <code dir="ltr">Properties</code></td></tr>
</tbody></table>

وفي <code dir="ltr">Display settings</code> نضبط دقة الشاشة (Resolution) وحجم النص والعناصر (Scale) واتجاه الشاشة (Orientation). وفي <code dir="ltr">Properties</code> للقرص نقرأ خانة <code dir="ltr">File system</code> لنتأكد أنها NTFS.

### <a id="t1-7"></a>1.7 أدوات الإدارة: lusrmgr.msc ومدير المهام

<b><code dir="ltr">lusrmgr.msc</code></b> أداة إدارة المستخدمين والمجموعات المحلية (Local Users and Groups)، نفتحها من مربع Run بكتابة اسمها. وفيها عقدتان:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">العقدة</th><th align="center" style="text-align:center">نستخدمها في</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Users</code></td><td align="center" style="text-align:center">عرض الحسابات المحلية وخصائص كل حساب، مثل تعطيله وانتمائه إلى مجموعات</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Groups</code></td><td align="center" style="text-align:center">عرض المجموعات وأعضاء كل مجموعة، مثل <code dir="ltr">Administrators</code></td></tr>
</tbody></table>

ومنها نفحص حساب مستخدم لنعرف حالته والمجموعات التي ينتمي إليها. أما <b>مدير المهام (Task Manager)</b> فيعرض ما يعمل على الجهاز وما يستهلكه من موارد، وهو ما يقابل <code dir="ltr">ps</code> و<code dir="ltr">top</code> في لينكس. ونفتحه بـ <code dir="ltr">Ctrl + Shift + Esc</code> أو بالنقر الأيمن على شريط المهام، وتبويباته:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">التبويب</th><th align="center" style="text-align:center">ما يعرضه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Processes</code></td><td align="center" style="text-align:center">التطبيقات والعمليات الجارية واستهلاكها للمعالج والذاكرة والقرص والشبكة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Performance</code></td><td align="center" style="text-align:center">رسومًا لأداء المعالج والذاكرة والقرص والشبكة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">App history</code></td><td align="center" style="text-align:center">استهلاك التطبيقات للموارد عبر الزمن</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Startup</code></td><td align="center" style="text-align:center">البرامج التي تعمل عند تشغيل الجهاز ويمكن تعطيلها</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Users</code></td><td align="center" style="text-align:center">المستخدمين المتصلين وما يستهلكه كل منهم</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Details</code></td><td align="center" style="text-align:center">تفاصيل أدق للعمليات مثل رقم العملية (PID) ومشغّلها</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Services</code></td><td align="center" style="text-align:center">خدمات النظام وحالتها</td></tr>
</tbody></table>

ولإنهاء عملية نضغط عليها بالزر الأيمن ثم <code dir="ltr">End task</code>.

### <a id="t1-8"></a>1.8 الزاوية الأمنية: ويندوز في عمل المحلل

ما تعلمناه هنا هو نقطة انطلاق التحقيق على أجهزة ويندوز، وأهم ما نراقبه:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">ما نراقبه</th><th align="center" style="text-align:center">لماذا</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">مجاري ADS</td><td align="center" style="text-align:center">يخفي فيها المهاجم بيانات أو برامج، ونكشفها بأوامر خاصة</td></tr>
<tr><td align="center" style="text-align:center">مجلد <code dir="ltr">System32</code></td><td align="center" style="text-align:center">أغلب عمليات النظام الأصلية تعمل منه، فعملية باسم نظامي تعمل من مجلد آخر مشبوهة</td></tr>
<tr><td align="center" style="text-align:center">حسابات المستخدمين</td><td align="center" style="text-align:center">حساب جديد أو عضو جديد في <code dir="ltr">Administrators</code> قد يكون وصولًا مخفيًا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center">UAC</td><td align="center" style="text-align:center">تعطيله أو خفض مستواه يسهّل تشغيل البرامج الضارة بصلاحيات عالية</td></tr>
<tr><td align="center" style="text-align:center">تبويب <code dir="ltr">Startup</code></td><td align="center" style="text-align:center">برنامج غير مألوف يعمل مع بدء الجهاز قد يكون طريقة للبقاء بعد إعادة التشغيل</td></tr>
<tr><td align="center" style="text-align:center">الإصدارات القديمة</td><td align="center" style="text-align:center">الإصدار الذي انتهى دعمه لا يتلقى تحديثات أمنية</td></tr>
</tbody></table>

وأوامر تساعد في الفحص:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">سؤال المحلل</th><th align="center" style="text-align:center">الأمر</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">ما العمليات الجارية؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">tasklist</code></td></tr>
<tr><td align="center" style="text-align:center">من الحسابات المحلية؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">net user</code></td></tr>
<tr><td align="center" style="text-align:center">من أعضاء مجموعة المسؤولين؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">net localgroup administrators</code></td></tr>
<tr><td align="center" style="text-align:center">هل للملف مجارٍ مخفية؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">dir /r</code></td></tr>
<tr><td align="center" style="text-align:center">كيف نعرض مجاري ملف في PowerShell؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Get-Item &lt;file&gt; -Stream *</code></td></tr>
</tbody></table>

والملفات المحمّلة من الإنترنت تحمل غالبًا مجرى باسم <code dir="ltr">Zone.Identifier</code> يحدد مصدرها، ووجوده يساعد في معرفة أصل الملف.

## <a id="cmds-1"></a>🧾 جدول أوامر الغرفة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">الأمر</th><th align="right" style="text-align:right">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="left" style="text-align:left"><code>Win + R</code></td><td align="right" style="text-align:right">فتح مربع Run</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>lusrmgr.msc</code></td><td align="right" style="text-align:right">فتح إدارة المستخدمين والمجموعات المحلية</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>Ctrl + Shift + Esc</code></td><td align="right" style="text-align:right">فتح مدير المهام</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>%windir%</code></td><td align="right" style="text-align:right">مسار مجلد ويندوز، وهو من متغيرات البيئة</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>tasklist</code></td><td align="right" style="text-align:right">عرض العمليات الجارية</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>net user</code></td><td align="right" style="text-align:right">عرض الحسابات المحلية</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>net localgroup administrators</code></td><td align="right" style="text-align:right">عرض أعضاء مجموعة المسؤولين</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>dir /r</code></td><td align="right" style="text-align:right">عرض مجاري البيانات المخفية للملفات</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>Get-Item -Stream *</code></td><td align="right" style="text-align:right">عرض مجاري ملف في PowerShell</td></tr>
</tbody></table>

## 🛡 نصيحة للمحلل الأمني

لا تحكم على العملية باسمها وحده، بل بمكان ملفها: العمليات النظامية تعمل من <code dir="ltr">System32</code>. وراجع المستخدمين المحليين وأعضاء <code dir="ltr">Administrators</code> دوريًا، وتأكد من تفعيل UAC، وافحص الملفات المشبوهة بحثًا عن مجارٍ مخفية.

<a id="room-2"></a>
<table align="center" width="100%"><tr><td align="center" style="text-align:center">

### 🚪 الغرفة 2: Windows Fundamentals Part 2 (أساسيات ويندوز: الجزء الثاني)

</td></tr></table>

تعرّفنا في هذه الغرفة على الأدوات الإدارية في ويندوز، ويُفتح معظمها من أداة واحدة هي تكوين النظام. نبدأ بتكوين النظام وإعداداته المتقدمة وتنبيهات UAC، ثم إدارة الحاسوب ومعلومات النظام ومراقب الموارد، وننتهي بموجه الأوامر وسجل ويندوز. والتطبيق على جهاز افتراضي يعمل بنظام Windows Server من الموقع.

<h2 dir="ltr" align="left" style="text-align:left">📌 Concepts Covered</h2>

### <a id="t2-1"></a>2.1 تكوين النظام والإعدادات المتقدمة

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 2:</b> <span dir="ltr">System Configuration and Advanced System Settings</span> (تكوين النظام والإعدادات المتقدمة)</td></tr></table>

<b>تكوين النظام (System Configuration)</b> أداة نفتحها بالأمر <code dir="ltr">msconfig</code>، وهدفها الأساسي تشخيص مشاكل إقلاع الجهاز، وليست أداة لإدارة برامج بدء التشغيل. وتتكون من خمسة تبويبات:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">التبويب</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">General</code></td><td align="center" style="text-align:center">نوع الإقلاع: <b>عادي (Normal)</b> يحمّل كل البرامج والخدمات، و<b>تشخيصي (Diagnostic)</b> يحمّل الأساسيات فقط، و<b>انتقائي (Selective)</b> نحدد فيه ما يُحمَّل</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Boot</code></td><td align="center" style="text-align:center">خيارات الإقلاع مثل الوضع الآمن (Safe Mode)</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Services</code></td><td align="center" style="text-align:center">كل الخدمات المثبتة مع حالتها واسم الشركة المصنّعة، ويمكن إخفاء خدمات مايكروسوفت لنرى ما أضافته برامج أخرى</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Startup</code></td><td align="center" style="text-align:center">لا فائدة تُذكر منه، فمايكروسوفت توجّه إلى تبويب <code dir="ltr">Startup</code> في مدير المهام</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Tools</code></td><td align="center" style="text-align:center">قائمة بأدوات النظام الإدارية، نشغّل الأداة بزر <code dir="ltr">Launch</code>، ويظهر أمرها كاملًا في خانة <code dir="ltr">Selected command</code></td></tr>
</tbody></table>

ومن <code dir="ltr">Tools</code> نفتح أدوات هذه الغرفة: <code dir="ltr">Change UAC Settings</code> و<code dir="ltr">Computer Management</code> و<code dir="ltr">System Information</code> و<code dir="ltr">Resource Monitor</code> و<code dir="ltr">Internet Protocol Configuration</code> و<code dir="ltr">Registry Editor</code>، إضافة إلى <code dir="ltr">About Windows</code> الذي يعرض إصدار ويندوز وبيانات ترخيصه، و<code dir="ltr">System Properties</code> و<code dir="ltr">Windows Troubleshooting</code> وغيرها.

أما <b>إعدادات النظام المتقدمة (Advanced System Settings)</b> فتفتح نافذة <b>System Properties</b> بالأمر <code dir="ltr">sysdm.cpl</code>، وفيها خمسة تبويبات: <code dir="ltr">Computer Name</code> لاسم الجهاز، و<code dir="ltr">Hardware</code> للأجهزة، و<code dir="ltr">Advanced</code> وهو الأهم، و<code dir="ltr">System Protection</code> لنقاط الاستعادة، و<code dir="ltr">Remote</code> لإعدادات الاتصال عن بُعد.

وفي <code dir="ltr">Advanced</code> ثلاثة أقسام لكل منها زر <code dir="ltr">Settings</code>. فـ<b>Performance</b> يضبط الأداء، وله ثلاثة تبويبات: المؤثرات البصرية (Visual Effects)، وخيارات متقدمة للمعالج والذاكرة الافتراضية (Advanced)، ومنع تنفيذ البيانات (DEP). و<b>User Profiles</b> يعرض ملفات تعريف المستخدمين على الجهاز. و<b>Startup and Recovery</b> يحدد النظام الافتراضي عند الإقلاع، وما يفعله ويندوز عند تعطله، كتسجيل حدث في السجل وإعادة التشغيل تلقائيًا وحفظ <b>ملف تفريغ الأعطال (Crash Dump)</b>.

وملف التفريغ نسخة من الذاكرة لحظة الانهيار يحلل بها المختص سبب الانهيار، وله أنواع: <code dir="ltr">Small memory dump</code> أصغرها ويحفظ معلومات أساسية فقط، و<code dir="ltr">Kernel memory dump</code> يحفظ ذاكرة النواة، و<code dir="ltr">Complete memory dump</code> يحفظ كل الذاكرة الفعلية، و<code dir="ltr">Automatic memory dump</code> مثل ذاكرة النواة لكن يدير النظام فيه حجم ملف التبديل بنفسه، و<code dir="ltr">Active memory dump</code> مثل الكامل مع حذف الصفحات غير المفيدة للتحليل.

ومن <code dir="ltr">System Protection</code> ننشئ <b>نقاط استعادة (Restore Points)</b> نعيد بها النظام إلى حالة سابقة عند حدوث مشكلة. وزر <code dir="ltr">Environment Variables</code> في تبويب <code dir="ltr">Advanced</code> يفتح متغيرات البيئة التي ذكرناها في الغرفة السابقة.

### <a id="t2-2"></a>2.2 تغيير إعدادات UAC

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 3:</b> <span dir="ltr">Change UAC Settings</span> (تغيير إعدادات UAC)</td></tr></table>

<b>التحكم في حساب المستخدم (UAC - User Account Control)</b> ميزة أمان في ويندوز تمنع أي برنامج من تنفيذ إجراء يحتاج صلاحيات مسؤول (Administrator) إلا بعد موافقة صريحة. والفكرة أن التغييرات الخطيرة، كتثبيت برنامج أو تعديل إعدادات النظام أو كتابة ملفات في مجلدات محمية، لا تحدث بصمت، فيظهر مربع يسأل: هل تسمح لهذا البرنامج بإجراء تغييرات على جهازك؟

والمهم أن UAC يعمل حتى لو كان الحساب الذي سجّلنا به مسؤولًا. فالبرامج التي نشغّلها تعمل افتراضيًا بصلاحيات مستخدم عادي، ولا ترتفع صلاحياتها إلى صلاحيات المسؤول إلا إذا وافقنا. أما المستخدم العادي فيطلب منه UAC كلمة مرور حساب مسؤول بدل الضغط على زر الموافقة فقط. وتُعرف الأيقونة الصغيرة بدرع أزرق وأصفر بجوار الأوامر التي تحتاج هذه الموافقة.

ولهذا قيمة أمنية كبيرة: فلو فتح المستخدم ملفًا ضارًا، لا يستطيع الملف تعديل النظام أو تثبيت نفسه بصلاحيات عالية دون أن يظهر مربع الموافقة وننتبه له. وهو ما قصدناه بأن UAC يحمي من البرامج الضارة التي تحاول رفع صلاحياتها دون علم المستخدم.

<b>إعدادات UAC (Change User Account Control settings)</b> هي أداة نضبط بها <b>مستوى التنبيه</b>، أي متى يظهر المربع. نفتحها من <code dir="ltr">Tools</code> في <code dir="ltr">msconfig</code> عبر <code dir="ltr">Change UAC Settings</code>، أو بالبحث عن <code dir="ltr">UAC</code> في قائمة ابدأ. وتظهر نافذة فيها مؤشر ننزلق به بين أربعة مستويات، من الأعلى أمانًا إلى الأقل، ويظهر بجانب كل مستوى وصف له. وتغيير المستوى يتطلب صلاحيات مسؤول، ويطلب موافقة UAC نفسه.

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المستوى</th><th align="center" style="text-align:center">متى يظهر التنبيه</th><th align="center" style="text-align:center">الحماية</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Always notify</code></td><td align="center" style="text-align:center">عند أي تثبيت أو تغيير من تطبيق، وعند تغييرنا إعدادات ويندوز</td><td align="center" style="text-align:center">الأعلى</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Default</code></td><td align="center" style="text-align:center">عند محاولة البرامج تغيير الجهاز فقط، مع تعتيم الشاشة (المستوى الافتراضي)</td><td align="center" style="text-align:center">عالية</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Notify without dimming</code></td><td align="center" style="text-align:center">مثل السابق لكن دون تعتيم الشاشة</td><td align="center" style="text-align:center">أقل</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Never notify</code></td><td align="center" style="text-align:center">لا ينبَّه أبدًا</td><td align="center" style="text-align:center">معدومة</td></tr>
</tbody></table>

وتعتيم الشاشة (Secure Desktop) ليس تفصيلًا شكليًا، فهو يعرض مربع الموافقة في بيئة معزولة لا تستطيع البرامج العادية التلاعب بها أو الضغط على زر الموافقة نيابة عن المستخدم، ولذلك فالمستوى الثالث أضعف رغم أن التنبيهات فيه متطابقة.

ولا ننزل بالمستوى إلى <code dir="ltr">Never notify</code> إلا لسبب واضح، فهو يُلغي عمليًا الحماية، وكل برنامج يعمل بصلاحيات المسؤول فورًا. وفي التحقيق الأمني، وجود UAC مُعطَّلًا على جهاز علامة تستحق التوقف عندها، فقد يكون أحدهم عطّله ليسهّل تشغيل برامج ضارة بصلاحيات عالية.

### <a id="t2-3"></a>2.3 إدارة الحاسوب

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 4:</b> <span dir="ltr">Computer Management</span> (إدارة الحاسوب)</td></tr></table>

<b>إدارة الحاسوب (Computer Management)</b> نفتحها بالأمر <code dir="ltr">compmgmt.msc</code>، وهي لوحة واحدة تجمع أدوات إدارية كثيرة في ثلاثة أقسام نمر عليها بالترتيب:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">القسم</th><th align="center" style="text-align:center">أبرز أدواته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">System Tools</code></td><td align="center" style="text-align:center">Task Scheduler، Event Viewer، Shared Folders، Local Users and Groups، Performance، Device Manager</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Storage</code></td><td align="center" style="text-align:center">Windows Server Backup، Disk Management</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Services and Applications</code></td><td align="center" style="text-align:center">Services، WMI Control</td></tr>
</tbody></table>

ففي <b>مجدول المهام (Task Scheduler)</b> ننشئ مهام تعمل تلقائيًا في وقت محدد، أو عند تسجيل الدخول أو الخروج، أو بشكل دوري، وندير ما أُنشئ سابقًا. وتعرض <code dir="ltr">Task Scheduler Library</code> المهام الموجودة وحالة كل منها ووقت تشغيلها القادم وآخر مرة عملت فيها. وعند اختيار مهمة نقرأ تفاصيلها من تبويباتها: <code dir="ltr">General</code> للمعلومات العامة، و<code dir="ltr">Triggers</code> لتوقيت التشغيل، و<code dir="ltr">Actions</code> لما تنفذه المهمة، و<code dir="ltr">Conditions</code> و<code dir="ltr">Settings</code> لشروط التنفيذ، و<code dir="ltr">History</code> لسجل التشغيل.

<p align="center">
  <img src="images/windows-task-scheduler-library.png" width="800" alt="مكتبة مجدول المهام"><br>
  <sub>مكتبة المهام المجدولة وتبويب Actions لمهمة محددة</sub>
</p>

و<b>عارض الأحداث (Event Viewer)</b> يعرض سجلات الأحداث، وهي مسار تدقيق يسجل ما يحدث على الجهاز، ويفيد في تشخيص الأعطال والتحقيق في النشاط المشبوه. وتنقسم نافذته إلى شجرة السجلات، ثم جزء الملخص، ثم جزء الإجراءات (Actions). وتحت <code dir="ltr">Windows Logs</code> ثلاثة سجلات قياسية إضافة إلى سجلات مخصصة تنشئها بعض التطبيقات:

<p align="center">
  <img src="images/windows-event-viewer-standard-logs.png" width="760" alt="السجلات القياسية في Event Viewer"><br>
  <sub>السجلات القياسية في Event Viewer</sub>
</p>

فسجل <code dir="ltr">Application</code> يحفظ أحداث البرامج ويقرر مطوّر كل برنامج ما يُسجَّل فيه. وسجل <code dir="ltr">System</code> يحفظ أحداث مكونات النظام، مثل فشل تحميل برنامج تشغيل عند الإقلاع. أما سجل <code dir="ltr">Security</code> فيحفظ محاولات تسجيل الدخول الناجحة والفاشلة واستخدام الموارد مثل إنشاء الملفات وحذفها، ولا يسجّل ذلك إلا بعد أن يفعّل المسؤول <b>التدقيق (Auditing)</b>. ولكل حدث نوع من خمسة أنواع:

<p align="center">
  <img src="images/windows-event-types-table.png" width="760" alt="أنواع الأحداث"><br>
  <sub>أنواع الأحداث الخمسة</sub>
</p>

فـ<code dir="ltr">Error</code> للمشاكل الكبيرة مثل فقدان البيانات، و<code dir="ltr">Warning</code> لما ينبئ بمشكلة محتملة مثل قلة مساحة القرص، و<code dir="ltr">Information</code> لعملية ناجحة لبرنامج أو خدمة، و<code dir="ltr">Success Audit</code> لمحاولة وصول ناجحة، و<code dir="ltr">Failure Audit</code> لمحاولة وصول فاشلة، والأخيران يخصان سجل <code dir="ltr">Security</code>. ولكل حدث رقم يسمى <b>Event ID</b> نبحث به عن الحدث المطلوب.

وفي <b>المجلدات المشتركة (Shared Folders)</b> ثلاثة أجزاء: <code dir="ltr">Shares</code> للمجلدات المشتركة على الشبكة، و<code dir="ltr">Sessions</code> للمستخدمين المتصلين حاليًا، و<code dir="ltr">Open Files</code> للملفات التي يفتحونها. وتظهر مع المشاركات التي ينشئها المستخدمون <b>مشاركات إدارية افتراضية</b> مثل <code dir="ltr">C&#36;</code> و<code dir="ltr">ADMIN&#36;</code> و<code dir="ltr">IPC&#36;</code>، وأسماء المشاركات المخفية تنتهي بالرمز <code dir="ltr">&#36;</code>. وأداة <code dir="ltr">Local Users and Groups</code> هي <code dir="ltr">lusrmgr.msc</code> التي رأيناها في الغرفة السابقة.

وفي <b>Performance</b> أداة <b>Performance Monitor</b> (<code dir="ltr">perfmon</code>) لعرض بيانات الأداء لحظة بلحظة أو من ملفات سجل، على الجهاز المحلي أو عن بعد. و<b>Device Manager</b> يعرض عتاد الجهاز ويضبطه، ومنه نعطّل جهازًا أو نحدّث برنامج تشغيله.

وفي <b>Storage</b> نجد <code dir="ltr">Disk Management</code> لتجهيز الأقراص الجديدة وتوسيع الأقسام (Partitions) وتصغيرها وتغيير حروف الأقراص، و<code dir="ltr">Windows Server Backup</code> للنسخ الاحتياطي في إصدارات الخوادم. وفي <b>Services and Applications</b> نجد <code dir="ltr">Services</code> لإدارة الخدمات وعرض خصائصها بتفصيل أكبر من تشغيلها وإيقافها، و<code dir="ltr">WMI Control</code> لضبط خدمة <b>WMI (Windows Management Instrumentation)</b> التي تتيح الإدارة عن بعد وكتابة السكربتات، وقد حلّ PowerShell محل أداة WMIC القديمة.

ولفتح أي أداة مباشرة من مربع Run نكتب أمرها: <code dir="ltr">taskschd.msc</code> لمجدول المهام، و<code dir="ltr">eventvwr.msc</code> لعارض الأحداث، و<code dir="ltr">fsmgmt.msc</code> للمجلدات المشتركة، و<code dir="ltr">perfmon</code> لمراقب الأداء، و<code dir="ltr">devmgmt.msc</code> لمدير الأجهزة، و<code dir="ltr">diskmgmt.msc</code> للأقراص، و<code dir="ltr">services.msc</code> للخدمات.

### <a id="t2-4"></a>2.4 معلومات النظام

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 5:</b> <span dir="ltr">System Information</span> (معلومات النظام)</td></tr></table>

<b>معلومات النظام (System Information)</b> نفتحها بالأمر <code dir="ltr">msinfo32</code>، وتجمع في مكان واحد تفاصيل العتاد ومكونات النظام والبرامج لأغراض التشخيص. وتنقسم إلى أربعة أقسام:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">القسم</th><th align="center" style="text-align:center">محتواه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">System Summary</code></td><td align="center" style="text-align:center">ملخص عام: اسم الجهاز ونظام التشغيل وإصداره والمعالج والذاكرة وإصدار BIOS</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Hardware Resources</code></td><td align="center" style="text-align:center">تفاصيل منخفضة المستوى موجهة للمتقدمين</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Components</code></td><td align="center" style="text-align:center">تفاصيل الأجهزة المثبتة كالشاشة والشبكة والتخزين</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Software Environment</code></td><td align="center" style="text-align:center">البرامج المثبتة والمضمّنة في النظام: برامج التشغيل والمهام الجارية والخدمات وبرامج بدء التشغيل والاتصالات الشبكية</td></tr>
</tbody></table>

ومن <code dir="ltr">Software Environment</code> نصل إلى <b>متغيرات البيئة (Environment Variables)</b>، وهي قيم تحفظ إعدادات النظام والبرامج مثل مسار مجلد تثبيت ويندوز. ونراها أيضًا من زر <code dir="ltr">Environment Variables</code> في الإعدادات المتقدمة.

### <a id="t2-5"></a>2.5 مراقب الموارد

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 6:</b> <span dir="ltr">Resource Monitor</span> (مراقب الموارد)</td></tr></table>

<b>مراقب الموارد (Resource Monitor)</b> نفتحه بالأمر <code dir="ltr">resmon</code> أو من تبويب <code dir="ltr">Performance</code> في مدير المهام، ويعرض استهلاك الموارد لحظة بلحظة بتفصيل أكبر من مدير المهام: استهلاك كل عملية على حدة، والاستهلاك الكلي للجهاز. وتعرض شاشته الرئيسية <code dir="ltr">Overview</code> أربعة أقسام، ولكل قسم تبويب مستقل بتفاصيل أكثر:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">القسم</th><th align="center" style="text-align:center">يراقب</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">CPU</code></td><td align="center" style="text-align:center">المعالج والعمليات التي تستهلكه</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Memory</code></td><td align="center" style="text-align:center">الذاكرة العشوائية واستخدامها</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Disk</code></td><td align="center" style="text-align:center">القراءة والكتابة على الأقراص</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Network</code></td><td align="center" style="text-align:center">الاتصالات واستهلاك الشبكة لكل عملية</td></tr>
</tbody></table>

ومن إمكاناته أن نقصر العرض على عملية واحدة، ونرى الملفات والمكتبات التي تفتحها (Handles و Modules)، ونشغّل الخدمات ونوقفها، ونكتشف الملفات المقفلة والعمليات المتعطلة (Deadlock).

<h2 dir="ltr" align="left" style="text-align:left">🛠 Commands & Hands-on</h2>

### <a id="t2-6"></a>2.6 موجه الأوامر

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 7:</b> <span dir="ltr">Command Prompt</span> (موجه الأوامر)</td></tr></table>

<b>موجه الأوامر (Command Prompt)</b> يشبه الـ Terminal في لينكس، نفتحه بكتابة <code dir="ltr">cmd</code> في مربع Run أو في البحث، أو من <code dir="ltr">Tools</code> في <code dir="ltr">msconfig</code> عبر <code dir="ltr">Internet Protocol Configuration</code> الذي يشغّل <code dir="ltr">ipconfig</code> داخله. وأهميته أنه ينفذ ما نفعله بالواجهة بأوامر أسرع، ويعمل على الخوادم التي لا واجهة لها. وأهم أوامره:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الأمر</th><th align="center" style="text-align:center">وظيفته</th><th align="center" style="text-align:center">ما يقابله في لينكس</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cls</code></td><td align="center" style="text-align:center">مسح الشاشة</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">clear</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">hostname</code></td><td align="center" style="text-align:center">عرض اسم الجهاز</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">hostname</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">whoami</code></td><td align="center" style="text-align:center">عرض المستخدم الحالي</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">whoami</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">dir</code></td><td align="center" style="text-align:center">عرض محتويات المجلد</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ls</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd &lt;path&gt;</code></td><td align="center" style="text-align:center">الانتقال إلى مجلد</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cd</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">type &lt;file&gt;</code></td><td align="center" style="text-align:center">عرض محتوى ملف</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">cat</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ipconfig</code></td><td align="center" style="text-align:center">عرض إعدادات عناوين الشبكة</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ip addr</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">netstat</code></td><td align="center" style="text-align:center">عرض إحصائيات البروتوكولات والاتصالات الحالية</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">ss</code></td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">net</code></td><td align="center" style="text-align:center">إدارة موارد الشبكة والمستخدمين والمجموعات والمشاركات</td><td dir="ltr" align="center" style="text-align:center">—</td></tr>
</tbody></table>

وبعض الأوامر لها خيارات تغيّر ما تعرضه: فـ<code dir="ltr">ipconfig /all</code> يعرض التفاصيل الكاملة للشبكة مثل خوادم DNS وعناوين MAC وحالة DHCP، و<code dir="ltr">netstat -ano</code> يعرض كل الاتصالات والمنافذ المفتوحة بالأرقام مع رقم العملية (PID) التي تملك كل اتصال. ولمعرفة خيارات أي أمر نكتب بعده <code dir="ltr">/?</code>، إلا أمر <code dir="ltr">net</code> فمساعدته بصيغة <code dir="ltr">net help &lt;subcommand&gt;</code>.

### <a id="t2-7"></a>2.7 محرر السجل

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 8:</b> <span dir="ltr">Registry Editor</span> (محرر السجل)</td></tr></table>

<b>سجل ويندوز (Windows Registry)</b> قاعدة بيانات هرمية مركزية يحفظ فيها النظام والبرامج إعداداتها: ملفات تعريف المستخدمين، والبرامج المثبتة وارتباطات أنواع الملفات بها، وإعدادات المجلدات والأيقونات، وقائمة العتاد، واستخدام المنافذ. وأداة عرضه وتعديله هي <b>Registry Editor</b> نفتحها بالأمر <code dir="ltr">regedit</code> أو من <code dir="ltr">Tools</code> في <code dir="ltr">msconfig</code>. وتتشكل بياناته من <b>مفاتيح (Keys)</b> تشبه المجلدات، وبداخلها <b>قيم (Values)</b>، وتتفرع من خمسة فروع رئيسية:

<ul dir="rtl"><li><code dir="ltr">HKEY_CLASSES_ROOT</code> يحفظ ارتباطات أنواع الملفات بالبرامج التي تفتحها.</li><li><code dir="ltr">HKEY_CURRENT_USER</code> يحفظ إعدادات المستخدم الذي سجّل الدخول حاليًا.</li><li><code dir="ltr">HKEY_LOCAL_MACHINE</code> يحفظ إعدادات الجهاز وتسري على كل المستخدمين.</li><li><code dir="ltr">HKEY_USERS</code> يحفظ إعدادات كل ملفات تعريف المستخدمين.</li><li><code dir="ltr">HKEY_CURRENT_CONFIG</code> يحفظ إعدادات ملف تعريف العتاد الحالي.</li></ul>

وتعديل السجل بشكل خاطئ قد يعطّل النظام، لذلك نأخذ نسخة احتياطية من المفتاح قبل تعديله ولا نغيّر قيمة لا نعرف أثرها.

### <a id="t2-8"></a>2.8 الزاوية الأمنية: أين يترك المهاجم أثره

أدوات هذه الغرفة هي ما يستخدمه المحلل لتتبع ما حدث على جهاز ويندوز. ونبدأ بسجلات الأحداث لنعرف ما حدث، ثم نفحص أماكن التشغيل التلقائي لنعرف كيف يبقى المهاجم، ثم الاتصالات والمشاركات.

ففي سجل <code dir="ltr">Security</code> نبحث بأرقام الأحداث: <code dir="ltr">4624</code> تسجيل دخول ناجح، و<code dir="ltr">4625</code> تسجيل دخول فاشل، و<code dir="ltr">4720</code> إنشاء حساب مستخدم، و<code dir="ltr">4732</code> إضافة عضو إلى مجموعة محلية، و<code dir="ltr">1102</code> مسح سجل الأمان. وفي سجل <code dir="ltr">System</code> يدل الحدث <code dir="ltr">7045</code> على تثبيت خدمة جديدة. وكثرة <code dir="ltr">4625</code> من مصدر واحد تدل على تخمين كلمات المرور، ووجود <code dir="ltr">1102</code> يعني أن أحدًا حاول إخفاء أثره.

ولكي يبقى المهاجم بعد إعادة التشغيل يستخدم عادة أحد أربعة أماكن: مفاتيح <code dir="ltr">Run</code> في السجل تحت المسار <code dir="ltr">Software\Microsoft\Windows\CurrentVersion\Run</code> في <code dir="ltr">HKCU</code> و<code dir="ltr">HKLM</code>، أو مجلد بدء التشغيل الذي نفتحه بالأمر <code dir="ltr">shell:startup</code>، أو مهمة مجدولة تعمل عند الإقلاع، أو خدمة جديدة. ولذلك نفحصها كلها ولا نكتفي بواحد.

ونراجع كذلك المشاركات، فالمشاركة المخفية غير الافتراضية مشبوهة، ونطابق الاتصالات المفتوحة برقم العملية لنعرف من يملكها. ونحمي ملفات التفريغ لأنها تحتوي ذاكرة النظام وقد تتضمن بيانات حساسة. ومن أوامر الفحص:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">سؤال المحلل</th><th align="center" style="text-align:center">الأمر</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">ما الاتصالات المفتوحة وأي عملية تملكها؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">netstat -ano</code></td></tr>
<tr><td align="center" style="text-align:center">ما اسم العملية صاحبة هذا الرقم؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">tasklist | findstr &lt;PID&gt;</code></td></tr>
<tr><td align="center" style="text-align:center">ما المهام المجدولة؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">schtasks /query</code></td></tr>
<tr><td align="center" style="text-align:center">ما برامج التشغيل التلقائي للمستخدم؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">reg query HKCU\Software\Microsoft\Windows\CurrentVersion\Run</code></td></tr>
<tr><td align="center" style="text-align:center">ما المشاركات على الجهاز؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">net share</code></td></tr>
<tr><td align="center" style="text-align:center">ما آخر أحداث سجل الأمان؟</td><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Get-WinEvent -LogName Security -MaxEvents 20</code></td></tr>
</tbody></table>

ونتأكد من أي مسار قبل لصقه في مربع Run أو شريط العنوان، لأن الخطأ فيه يوجهنا إلى مكان غير مقصود.

## <a id="cmds-2"></a>🧾 جدول أوامر الغرفة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">الأمر</th><th align="right" style="text-align:right">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="left" style="text-align:left"><code>msconfig / sysdm.cpl</code></td><td align="right" style="text-align:right">فتح تكوين النظام وإعداداته المتقدمة</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>compmgmt.msc</code></td><td align="right" style="text-align:right">فتح إدارة الحاسوب</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>taskschd.msc / eventvwr.msc / fsmgmt.msc</code></td><td align="right" style="text-align:right">فتح مجدول المهام وعارض الأحداث والمجلدات المشتركة</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>diskmgmt.msc / devmgmt.msc / services.msc / perfmon</code></td><td align="right" style="text-align:right">فتح إدارة الأقراص والأجهزة والخدمات ومراقب الأداء</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>msinfo32 / resmon</code></td><td align="right" style="text-align:right">فتح معلومات النظام ومراقب الموارد</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>cmd</code></td><td align="right" style="text-align:right">فتح موجه الأوامر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>cls / hostname / whoami</code></td><td align="right" style="text-align:right">مسح الشاشة، واسم الجهاز، والمستخدم الحالي</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>dir / cd / type</code></td><td align="right" style="text-align:right">عرض مجلد، والانتقال، وعرض ملف</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>ipconfig /all</code></td><td align="right" style="text-align:right">عرض إعدادات الشبكة بالتفصيل</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>netstat -ano</code></td><td align="right" style="text-align:right">عرض الاتصالات والمنافذ مع رقم العملية</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>&lt;command&gt; /?</code></td><td align="right" style="text-align:right">عرض مساعدة أي أمر</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>regedit</code></td><td align="right" style="text-align:right">فتح محرر السجل</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>shell:startup</code></td><td align="right" style="text-align:right">فتح مجلد بدء التشغيل للمستخدم الحالي</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>schtasks /query</code></td><td align="right" style="text-align:right">عرض المهام المجدولة</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>reg query</code></td><td align="right" style="text-align:right">عرض قيم مفتاح في السجل</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>net share</code></td><td align="right" style="text-align:right">عرض المشاركات</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>Get-WinEvent</code></td><td align="right" style="text-align:right">قراءة سجلات الأحداث في PowerShell</td></tr>
</tbody></table>

## 🛡 نصيحة للمحلل الأمني

افحص أماكن التشغيل التلقائي كلها وليس واحدًا فقط: مفاتيح <code dir="ltr">Run</code> ومجلد <code dir="ltr">Startup</code> والمهام المجدولة والخدمات، فالمهاجم قد يستخدم أيًا منها. وراقب المشاركات المخفية والاتصالات غير المألوفة، وانظر في سجل <code dir="ltr">Security</code> قبل أي استنتاج، وانتبه إلى حدث مسح السجلات.

<a id="room-3"></a>
<table align="center" width="100%"><tr><td align="center" style="text-align:center">

### 🚪 الغرفة 3: Windows Fundamentals Part 3 (أساسيات ويندوز: الجزء الثالث)

</td></tr></table>

تعرّفنا في هذه الغرفة على ميزات الأمان المدمجة في ويندوز. نبدأ بتحديثات ويندوز، ثم أداة Windows Security بأقسامها: الحماية من الفيروسات وجدار الحماية والتحكم في التطبيقات والمتصفح وأمان الجهاز، ثم تشفير الأقراص BitLocker والنسخ الظلية (VSS)، وننتهي بتكتيك المهاجمين Living Off The Land. والتطبيق على جهاز افتراضي يعمل بنظام Windows Server من الموقع بعد الاتصال به بسطح المكتب البعيد (RDP) بحساب <code dir="ltr">Administrator</code>.

<h2 dir="ltr" align="left" style="text-align:left">📌 Concepts Covered</h2>

### <a id="t3-1"></a>3.1 تحديثات ويندوز

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 2:</b> <span dir="ltr">Windows Updates</span> (تحديثات ويندوز)</td></tr></table>

<b>تحديثات ويندوز (Windows Update)</b> خدمة تنزّل إصلاحات الأخطاء وتحديثات الأمان وتثبّتها، وهي أبسط وأهم خط دفاع، لأن أغلب الاختراقات تستغل ثغرات معروفة صدر لها تحديث ولم يُثبَّت بعد. وتصدر مايكروسوفت تحديثاتها الدورية في <b>Patch Tuesday</b>، أي ثاني يوم ثلاثاء من كل شهر، وقد تُصدر تحديثات عاجلة خارج هذا الموعد عند ظهور ثغرة خطيرة تُستغل فعليًا.

نصل إلى الخدمة من <code dir="ltr">Settings</code> ثم <code dir="ltr">Update &amp; Security</code>، أو من مربع Run بالأمر <code dir="ltr">control /name Microsoft.WindowsUpdate</code>. وتعرض الشاشة حالة التحديثات وسجل ما ثُبِّت وخيارات تأجيل التحديث وجدولة <b>إعادة التشغيل (Restart required)</b> التي تلزم لإتمام بعض التحديثات.

وفي جهاز المختبر تظهر إعدادات التحديث <b>مُدارة (Managed)</b> ولا توجد تحديثات متاحة، لأن الجهاز معزول عن الإنترنت ولا يتصل بخوادم مايكروسوفت. ومن المراجع التي ذكرتها الغرفة: <b>Microsoft Security Update Guide</b> لمعرفة ثغرات كل تحديث، و<b>Windows Updates FAQ</b>.

### <a id="t3-2"></a>3.2 أمان ويندوز (Windows Security)

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 3:</b> <span dir="ltr">Windows Security</span> (أمان ويندوز)</td></tr></table>

<b>Windows Security</b> هي المركز الذي تُدار منه أدوات حماية الجهاز والبيانات في مكان واحد. نفتحها من <code dir="ltr">Settings</code> ثم <code dir="ltr">Update &amp; Security</code> ثم <code dir="ltr">Windows Security</code>، وزر <code dir="ltr">Open Windows Security</code>. وتعرض الصفحة الرئيسية مناطق الحماية، وركّزت الغرفة على أربع منها:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">منطقة الحماية</th><th align="center" style="text-align:center">ما تتولاه</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Virus &amp; threat protection</code></td><td align="center" style="text-align:center">فحص الملفات وكشف الفيروسات والتهديدات والحماية من الفدية</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Firewall &amp; network protection</code></td><td align="center" style="text-align:center">التحكم في حركة البيانات الداخلة والخارجة من الشبكة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">App &amp; browser control</code></td><td align="center" style="text-align:center">حماية من المواقع والتطبيقات والملفات الضارة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Device security</code></td><td align="center" style="text-align:center">حماية عتاد الجهاز ونواة النظام</td></tr>
</tbody></table>

<p align="center">
  <img src="images/windows-security-areas.svg" width="760" alt="مناطق الحماية"><br>
  <sub>مناطق الحماية الأربع في Windows Security</sub>
</p>

وتوجد مناطق أخرى لا تدخل في الغرفة، مثل <code dir="ltr">Account protection</code> لحماية الحساب وتسجيل الدخول، و<code dir="ltr">Device performance &amp; health</code> لصحة الجهاز، و<code dir="ltr">Family options</code> للرقابة الأبوية.

ويظهر بجانب كل منطقة <b>رمز حالة</b> بثلاثة ألوان نقرأ منها وضع الجهاز بنظرة واحدة:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">اللون</th><th align="center" style="text-align:center">المعنى</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">الأخضر (Green)</td><td align="center" style="text-align:center">الجهاز محمي ولا توجد إجراءات مطلوبة</td></tr>
<tr><td align="center" style="text-align:center">الأصفر (Yellow)</td><td align="center" style="text-align:center">يوجد تنبيه أو توصية تحتاج مراجعة</td></tr>
<tr><td align="center" style="text-align:center">الأحمر (Red)</td><td align="center" style="text-align:center">تحذير يحتاج تدخلًا فوريًا</td></tr>
</tbody></table>

وتختلف الواجهة شكليًا بين Windows Server 2019 وإصدارات Windows 10 Home وPro، لكن المناطق والوظائف نفسها.

### <a id="t3-3"></a>3.3 الحماية من الفيروسات والتهديدات

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 4:</b> <span dir="ltr">Virus & threat protection</span> (الحماية من الفيروسات والتهديدات)</td></tr></table>

منطقة <b>Virus &amp; threat protection</b> هي أول ما نراجعه، فهي تحمي الجهاز من الفيروسات وبقية البرمجيات الضارة. وتنقسم إلى قسمين رئيسيين: <code dir="ltr">Current threats</code> الذي يعرض التهديدات الحالية وخيارات الفحص وسجل التهديدات، و<code dir="ltr">Virus &amp; threat protection settings</code> الذي نضبط منه خصائص الحماية.

ففي <code dir="ltr">Current threats</code> ثلاثة خيارات للفحص تختلف في الشمول والزمن:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">نوع الفحص</th><th align="center" style="text-align:center">ماذا يفحص</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Quick scan</code></td><td align="center" style="text-align:center">الأماكن الأكثر عرضة للإصابة في النظام، وهو سريع</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Full scan</code></td><td align="center" style="text-align:center">كل الملفات والبرامج الجارية على القرص، ويستغرق وقتًا أطول</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Custom scan</code></td><td align="center" style="text-align:center">ملف أو مجلد نحدده بأنفسنا</td></tr>
</tbody></table>

ومن السجل نعرف ما حدث: <code dir="ltr">Last scan</code> يعرض نتيجة آخر فحص، و<code dir="ltr">Quarantined threats</code> التهديدات المعزولة التي لا يمكنها العمل، و<code dir="ltr">Allowed threats</code> التهديدات التي سمحنا بها يدويًا، وهي قائمة نراجعها بحذر لأن كل عنصر فيها استثناء من الحماية. ويمكن أيضًا فحص ملف بعينه بالزر الأيمن عليه واختيار <code dir="ltr">Scan with Microsoft Defender</code>.

أما إعدادات الحماية (<code dir="ltr">Manage settings</code>) فهي:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الإعداد</th><th align="center" style="text-align:center">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Real-time protection</code></td><td align="center" style="text-align:center">يفحص الملفات والعمليات لحظة فتحها أو تشغيلها، ويجب إبقاؤه مفعّلًا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Cloud-delivered protection</code></td><td align="center" style="text-align:center">يستعين بقاعدة مايكروسوفت السحابية لكشف التهديدات الجديدة بسرعة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Automatic sample submission</code></td><td align="center" style="text-align:center">يرسل عينات الملفات المشبوهة إلى مايكروسوفت للتحليل</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Controlled folder access</code></td><td align="center" style="text-align:center">يمنع البرامج غير الموثوقة من تعديل مجلدات محددة، وهو أساس الحماية من الفدية</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Exclusions</code></td><td align="center" style="text-align:center">ملفات ومجلدات وعمليات يتجاهلها الفحص</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Notifications</code></td><td align="center" style="text-align:center">ضبط التنبيهات التي تصل إلينا</td></tr>
</tbody></table>

والحماية من برامج الفدية (<b>Ransomware protection</b>) تقوم على خاصية <code dir="ltr">Controlled folder access</code> مع الحماية اللحظية. ولتفعيلها نضغط <code dir="ltr">Manage controlled folder access</code> تحت <code dir="ltr">Controlled folder access</code>، ونحدد المجلدات المحمية والتطبيقات المسموح لها. وبجانب ذلك نحدّث التعريفات من <code dir="ltr">Virus &amp; threat protection updates</code> ثم <code dir="ltr">Check for updates</code> لتعرف الأداة أحدث التهديدات.

وفي جهاز المختبر تكون <code dir="ltr">Real-time protection</code> <b>مُعطَّلة</b> لتقليل مشاكل الأداء، لأنه لا اتصال بالإنترنت ولا تهديدات فيه. أما على أجهزتنا الشخصية فيجب إبقاؤها مفعّلة، إلا إذا ثبّتنا بديلًا من طرف ثالث (3rd party product). وعند إضافة <code dir="ltr">Exclusions</code> أو السماح بتهديد في <code dir="ltr">Allowed threats</code> نكون حذرين جدًا، لأن استثناء مجلد كامل قد يجعله مخبأً مثاليًا للبرمجيات الضارة دون أن يفحصه أحد.

### <a id="t3-4"></a>3.4 جدار الحماية وحماية الشبكة

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 5:</b> <span dir="ltr">Firewall & network protection</span> (جدار الحماية وحماية الشبكة)</td></tr></table>

<b>جدار حماية ويندوز (Windows Defender Firewall)</b> يتحكم في حركة البيانات (Traffic) الداخلة إلى الجهاز والخارجة منه. وتشبيهه أنه حارس أمن عند بوابة الجهاز: ينظر إلى كل اتصال ويقرر السماح أو المنع بحسب قواعد محددة، وأهمها <b>المنافذ (Ports)</b> التي يستخدمها كل برنامج للتواصل. نفتحه من <code dir="ltr">Firewall &amp; network protection</code> في Windows Security.

ولا يعامل الجدار كل الشبكات بنفس الدرجة، بل يضع لكل نوع <b>ملف تعريف (Profile)</b> بإعدادات منفصلة:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الملف</th><th align="center" style="text-align:center">متى يُستخدم</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Domain</code></td><td align="center" style="text-align:center">عند الاتصال بشبكة مؤسسة فيها نطاق (Domain)</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Private</code></td><td align="center" style="text-align:center">شبكة نثق بها مثل شبكة المنزل</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Public</code></td><td align="center" style="text-align:center">شبكة غير موثوقة مثل المقاهي والمطارات، وتكون الحماية فيها الأشد</td></tr>
</tbody></table>

ويظهر لكل شبكة رمز حالة خاص بها يبيّن إن كان الجدار مفعّلًا. وبعد اختيار ملف التعريف نجد خيارات التحكم الآتية:

<ul dir="rtl"><li><b>تشغيل أو إيقاف الجدار (Turn on/off)</b> لهذا الملف، ولا نوقفه إلا لسبب واضح.</li><li><b>حظر كل الاتصالات الواردة (Block all incoming connections)</b> حتى للتطبيقات المسموحة، وهو مناسب للشبكات العامة.</li><li><b>السماح لتطبيق بالمرور (Allow an app through firewall)</b>، ويعرض زر <code dir="ltr">Details</code> معلومات عن التطبيق، ويمكن اختيار السماح له في شبكات <code dir="ltr">Private</code> أو <code dir="ltr">Public</code> أو كليهما.</li></ul>

ولضبط أدق نفتح <b>الإعدادات المتقدمة (Advanced Settings)</b> بالأمر <code dir="ltr">WF.msc</code>، وتظهر فيها <b>قواعد الدخول (Inbound Rules)</b> و<b>قواعد الخروج (Outbound Rules)</b> و<b>قواعد الاتصال الآمن (Connection Security Rules)</b> وجزء المراقبة. ومرجع أفضل الممارسات هو توثيق مايكروسوفت للجدار.

### <a id="t3-5"></a>3.5 التحكم في التطبيق والمتصفح

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 6:</b> <span dir="ltr">App & browser control</span> (التحكم في التطبيق والمتصفح)</td></tr></table>

منطقة <b>App &amp; browser control</b> تحمي من التطبيقات والملفات والمواقع الضارة، وأداتها الرئيسية <b>Microsoft Defender SmartScreen</b>. وهي تحمي من مواقع التصيد (Phishing) ومن المواقع والتطبيقات المعروفة بأنها تنشر برمجيات خبيثة، وتفحص الملفات غير المعروفة التي تُحمَّل من الويب وتحذّر قبل تشغيلها.

ولكل نوع من الحماية في SmartScreen ثلاث حالات:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الحالة</th><th align="center" style="text-align:center">الأثر</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Warn</code></td><td align="center" style="text-align:center">يعرض تحذيرًا ونقرر نحن المتابعة أو لا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Block</code></td><td align="center" style="text-align:center">يمنع التشغيل أو الدخول تمامًا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Off</code></td><td align="center" style="text-align:center">لا حماية ولا تحذير</td></tr>
</tbody></table>

ويتفرع منها فحص التطبيقات والملفات (<code dir="ltr">Check apps and files</code>) لما نحمله من الإنترنت، ويظهر أيضًا إعداد لفحص ما يفتحه المتصفح.

وفي المنطقة نفسها <b>الحماية من الاستغلال (Exploit protection)</b>، وهي مدمجة في Windows 10 وWindows Server 2019، وتضيف تقنيات تصعّب على المهاجم استغلال ثغرة في برنامج ما حتى لو وُجدت. ولها إعدادات على مستوى النظام وإعدادات خاصة بكل برنامج. وتوصي الغرفة بإبقاء الإعدادات الافتراضية ما لم نكن متأكدين تمامًا مما نفعل، لأن تغييرها قد يعطّل برامج سليمة.

### <a id="t3-6"></a>3.6 أمان الجهاز

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 7:</b> <span dir="ltr">Device security</span> (أمان الجهاز)</td></tr></table>

منطقة <b>Device security</b> تتعلق بحماية العتاد ونواة النظام نفسها من أسفل. وأهم ما فيها:

<ul dir="rtl"><li><b>عزل النواة (Core isolation)</b> يعزل عمليات النظام الحساسة عن بقية البرامج. وفيه <b>تكامل الذاكرة (Memory Integrity)</b> الذي يمنع حقن أكواد خبيثة في العمليات عالية الأمان.</li><li><b>معالج الأمان (Security processor)</b> ويعرض معلومات <b>TPM</b> وحالته.</li></ul>

و<b>TPM (Trusted Platform Module)</b> شريحة تشفير مبنية في العتاد (Hardware-based) ومقاومة للعبث (Tamper-resistant)، تخزن مفاتيح التشفير وبيانات التحقق بعيدًا عن متناول البرمجيات، ولا يمكن لبرنامج عادي قراءتها. وتعتمد عليها ميزات أخرى مثل BitLocker كما سنرى. وتوصي الغرفة كذلك بإبقاء إعدادات هذه المنطقة افتراضية.

### <a id="t3-7"></a>3.7 تشفير الأقراص BitLocker

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 8:</b> <span dir="ltr">BitLocker</span> (تشفير الأقراص)</td></tr></table>

<b>BitLocker Drive Encryption</b> ميزة تشفّر القرص بالكامل، فتحمي البيانات إن فُقد الجهاز أو سُرق أو أُخرج من الخدمة بشكل غير سليم (Inappropriately decommissioned)، إذ لا يستطيع من يسحب القرص ويضعه في جهاز آخر قراءة ما عليه دون المفتاح.

ويتكامل BitLocker مع <b>TPM</b> (إصدار 1.2 أو أحدث)، فتتحقق الشريحة من أن النظام لم يُعبث به أثناء وضع عدم الاتصال (Offline) قبل أن تفتح مفتاح القرص. ويمكن في الأجهزة التي بلا TPM استخدام بديل مثل كلمة مرور أو USB بعد ضبط سياسة معينة. ومن المهم حفظ <b>مفتاح الاسترداد (Recovery key)</b> في مكان آمن خارج الجهاز، لأن فقدانه مع تعذر فتح القرص يعني فقدان البيانات.

وميزة BitLocker <b>غير متوفرة</b> في جهاز المختبر، فالمطلوب فهمها نظريًا.

### <a id="t3-8"></a>3.8 خدمة النسخ الظلي (Volume Shadow Copy)

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 9:</b> <span dir="ltr">Volume Shadow Copy Service</span> (خدمة النسخ الظلي)</td></tr></table>

<b>Volume Shadow Copy Service (VSS)</b> خدمة تنشئ <b>نسخًا ظلية (Shadow Copies)</b> من حالة القرص في لحظة معينة، وتسمى أيضًا Snapshot أو Point-in-time copy. وتحفظ هذه النسخ في مجلد النظام المحمي <code dir="ltr">System Volume Information</code>. وبها نستعيد ملفًا حُذف أو عُدّل بالخطأ، أو نعيد النظام كاملًا إلى حالة سابقة.

ولتفعيل هذه الحماية ندخل <code dir="ltr">sysdm.cpl</code> ثم تبويب <code dir="ltr">System Protection</code> الذي رأيناه في الغرفة السابقة، ونختار القرص ونضغط <code dir="ltr">Configure</code>. وبعد التفعيل نجد المهام الآتية:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">المهمة</th><th align="center" style="text-align:center">وظيفتها</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Create a restore point</code></td><td align="center" style="text-align:center">إنشاء نقطة استعادة يدويًا</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Perform system restore</code></td><td align="center" style="text-align:center">إعادة النظام إلى نقطة استعادة سابقة</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Configure restore settings</code></td><td align="center" style="text-align:center">تفعيل الحماية وتحديد المساحة المخصصة لها</td></tr>
<tr><td dir="ltr" align="center" style="text-align:center"><code dir="ltr">Delete restore points</code></td><td align="center" style="text-align:center">حذف نقاط الاستعادة المحفوظة</td></tr>
</tbody></table>

والتطبيق العملي في الغرفة هو تهيئة النسخ الظلية من هذه الإعدادات المتقدمة.

### <a id="t3-9"></a>3.9 الزاوية الأمنية: الاستغلال بأدوات ويندوز نفسها

<table align="center"><tr><td align="center" style="text-align:center">🧩 <b>التاسك 10:</b> <span dir="ltr">Conclusion</span> (الخاتمة)</td></tr></table>

من منظور المحلل، لا تكفي معرفة الميزات، فلكل ميزة وجه آخر يستهدفه المهاجم. فالنسخ الظلية والتحديثات وجدار الحماية والمضاد كلها أهداف، ولذلك نراقب أي محاولة لإضعافها. وأبرز ما نبحث عنه:

<table dir="rtl" width="100%">
<thead><tr><th align="center" style="text-align:center">الميزة</th><th align="center" style="text-align:center">ما يفعله المهاجم</th><th align="center" style="text-align:center">ما نراقبه</th></tr></thead>
<tbody>
<tr><td align="center" style="text-align:center">النسخ الظلية</td><td align="center" style="text-align:center">برامج الفدية تحذفها حتى لا يستطيع الضحية استعادة ملفاته</td><td align="center" style="text-align:center">أوامر حذف النسخ الظلية مثل <code dir="ltr">vssadmin delete shadows</code></td></tr>
<tr><td align="center" style="text-align:center">المضاد (Defender)</td><td align="center" style="text-align:center">تعطيل الحماية اللحظية أو إضافة استثناءات لمجلدات الأدوات الضارة</td><td align="center" style="text-align:center">تغييرات <code dir="ltr">Exclusions</code> وإيقاف <code dir="ltr">Real-time protection</code></td></tr>
<tr><td align="center" style="text-align:center">جدار الحماية</td><td align="center" style="text-align:center">إضافة قاعدة تفتح منفذًا لتسهيل الاتصال بالمهاجم</td><td align="center" style="text-align:center">قواعد الدخول الجديدة غير المعروفة</td></tr>
<tr><td align="center" style="text-align:center"><code dir="ltr">UAC</code> والتحديثات</td><td align="center" style="text-align:center">تعطيلها لتسهيل رفع الصلاحيات واستغلال ثغرات قديمة</td><td align="center" style="text-align:center">مستوى <code dir="ltr">UAC</code> وتأخر التحديثات</td></tr>
</tbody></table>

ويربط هذا بتكتيك <b>Living Off The Land (LOTL)</b>، وهو أن يستغل المهاجم الأدوات المدمجة في ويندوز نفسها، مثل <code dir="ltr">PowerShell</code> و<code dir="ltr">cmd</code> و<code dir="ltr">WMI</code> والمهام المجدولة، بدل جلب برامج خارجية، فيتجنب الاكتشاف لأن هذه الأدوات موثوقة ويستخدمها الإداريون كل يوم. ولذلك لا يكفي أن نحكم على أداة بأنها نظامية، بل نسأل: من شغّلها؟ وبأي معاملات؟ ومن أين؟ وهل يتوافق ذلك مع عمل المستخدم؟

ومن أدوات التتبع: تفعيل تسجيل إنشاء العمليات مع سطر أوامرها، وهو الحدث <code dir="ltr">4688</code> في سجل <code dir="ltr">Security</code>، وتسجيل أوامر PowerShell في الحدث <code dir="ltr">4104</code>.

## <a id="cmds-3"></a>🧾 جدول أوامر الغرفة

<table dir="rtl" width="100%">
<thead><tr><th align="right" style="text-align:right">الأمر</th><th align="right" style="text-align:right">وظيفته</th></tr></thead>
<tbody>
<tr><td dir="ltr" align="left" style="text-align:left"><code>control /name Microsoft.WindowsUpdate</code></td><td align="right" style="text-align:right">فتح Windows Update</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>WF.msc</code></td><td align="right" style="text-align:right">فتح جدار الحماية بالإعدادات المتقدمة</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>sysdm.cpl</code></td><td align="right" style="text-align:right">فتح خصائص النظام وتبويب System Protection</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>tpm.msc</code></td><td align="right" style="text-align:right">عرض حالة شريحة TPM</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>manage-bde -status</code></td><td align="right" style="text-align:right">عرض حالة تشفير BitLocker للأقراص</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>vssadmin list shadows</code></td><td align="right" style="text-align:right">عرض النسخ الظلية الموجودة</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>Get-MpComputerStatus</code></td><td align="right" style="text-align:right">عرض حالة Defender في PowerShell</td></tr>
<tr><td dir="ltr" align="left" style="text-align:left"><code>Get-NetFirewallProfile</code></td><td align="right" style="text-align:right">عرض حالة ملفات تعريف الجدار في PowerShell</td></tr>
</tbody></table>

## 🛡 نصيحة للمحلل الأمني

لا تحكم على الأداة بأنها نظامية فقط، فالمهاجم يستخدم أدوات ويندوز نفسها. انظر إلى من شغّلها وبأي معاملات ومن أين. وراقب كل ما يُضعف الحماية: إيقاف <code dir="ltr">Defender</code> أو إضافة <code dir="ltr">Exclusions</code> أو فتح منفذ في الجدار أو تعطيل <code dir="ltr">UAC</code> أو حذف النسخ الظلية، وتأكد من وجود نسخ احتياطية غير متصلة بالشبكة.

</div>