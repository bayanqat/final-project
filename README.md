# Madar | Final Project (HTML & CSS)

## File map

```
index.html                 Home
courses.html               Courses
course.html                Web course details
schedule.html              Session schedule
contact.html               Contact
widgets/preview.html       Outer preview (iframe inside course.html)
widgets/session-card.html  Session card (iframe inside preview.html)
css/shared.css             Shared design system (used by every page)
css/index.css              Home only
css/courses.css            Courses only
css/course.css             Course details only
css/schedule.css           Schedule only
css/contact.css            Contact only
css/preview.css            preview.html only
css/session-card.css       session-card.html only
assets/guide.pdf           Downloadable guide
texts/                     Page texts from the brief
reference/                 Reference images from the brief
screenshots/               My screenshots (pages, widgets, test states)
```

## How to open the site

افتح مجلد المشروع في VS Code، ثم كليك يمين على `index.html` واختار **Open with Live Server**.
كل المسارات نسبية، فالموقع بيشتغل كمان لو نزلت المستودع بمجلد جديد.

## Shared components

| Component | Pages that use it |
|---|---|
| `.container` | كل الصفحات الخمسة |
| `.site-header` / `.site-footer` | index, courses, course, schedule, contact |
| `.help-link` (زر ؟ الثابت) | index, courses, course, schedule, contact |
| `.page-intro` | courses, course, schedule, contact |
| `.section-heading` | index, courses, schedule, contact |
| `.btn` / `.btn-primary` | index, courses, course, schedule, contact |
| `.btn-secondary` | index, courses, course, schedule |
| `.card` | index, courses, course, schedule, contact |
| `.course-card` / `.grid-3` | index, courses |
| `.badge` / `.badge-amber` | كل الصفحات + preview.html |
| `.cta-strip` | index, courses, schedule, contact |

## Grid decisions

**لوحة المهارات في الرئيسية (`.skills-board`)** فيها الأنواع الثلاثة من المحاذاة:

- **محاذاة مجموعة المسارات:** `justify-content: center` و `align-content: center`.
  الأعمدة 3 × 180 مع فجوتين 24، يعني 588px. عرض اللوحة من جوا (بعد الحشوة والحد) 1070px.
  الفراغ المتاح: **1070 − 588 = 482px**، فبيتوزع 241px على كل جهة. هاد الفراغ هو اللي بخلّي التوسيط واضح.
  وعموديا: الارتفاع من جوا 230، والصفين 64 + 64 + 24 = 152، يعني الفراغ 78px (39 فوق و39 تحت).
  **ليش `justify-content` بيأثر هون؟** لأنه في فراغ يوزعه. `justify-content` بيحرك الأعمدة كمجموعة وحدة جوا الفراغ اللي ضايل.
  لو الأعمدة كانت `1fr` مثلا، كانت رح تاخد العرض كله (1070px)، والفراغ يصير 0، فـ `justify-content: center` ما بيعمل أي فرق.
  عشان هيك حطيت الأعمدة بعرض ثابت 180px، فضل 482px فاضيين، وهيك صار التوسيط باين.
  وعموديا نفس الإشي: لو ما في ارتفاع ثابت 280، اللوحة كانت رح تاخد ارتفاع الصفين بس، والفراغ يصير 0، و`align-content` ما بيعمل إشي. الـ 280 هي اللي بتعطي الـ 78px الزيادة.
- **محاذاة العناصر داخل الخلايا:** `justify-items: center` و `align-items: center`.
  كل خلية 180×64 والمربع 140×44، فبيضل في نص خليته.
- **محاذاة عنصر واحد:** `.skill-special` (DevTools) عليه `justify-self: start` و `align-self: end`.
  بيروح لبداية الخلية (اليمين لأن الصفحة RTL) ولتحتها، ولهيك نازل 10px عن باقي الصف.

أماكن تانية:
- `course.css`: ‏`.summary` عليها `align-self: start`، عشان البطاقة ما تتمدد بطول العمود، ويقدر الـ sticky يشتغل.
- `contact.css`: ‏`.contact-card` عليها `justify-items: start`، عشان الأيقونة والرابط ما يتمددوا لعرض البطاقة.
- `schedule.css`: ‏`.schedule-layout` عليها `align-items: start`، عشان بطاقة التذكير تاخد ارتفاعها بس.

## Link test results

قارنت كل `href` بكل صفحة مع `links.csv` وطلعوا نفس الترتيب، وجربت الروابط من Live Server.

| Link | From page | Expected | Result |
|---|---|---|---|
| القائمة الرئيسية | كل الصفحات | بتفتح الصفحة، والصفحة الحالية عليها `aria-current` | ✔ |
| بطاقة WEB | index, courses | `course.html` | ✔ |
| «اسأل عن المسار» | index, courses | `contact.html` | ✔ |
| مسار الرجوع (breadcrumb) | course | `index.html` و `courses.html` | ✔ |
| خطة التعلّم | footer, course, schedule | `course.html#syllabus` بينزل للقسم | ✔ |
| شاهد المواعيد | course | `schedule.html#week-1` | ✔ |
| تحميل الدليل | footer, course, schedule | `assets/guide.pdf` مع `download` | ✔ بينزل الملف |
| البريد / الهاتف | contact | `mailto:` و `tel:` | ✔ بيفتح تطبيق البريد |
| الأسئلة المتكررة | footer | `contact.html#faq` | ✔ |
| الأساسيات / التطبيق والمشروعات | courses | `#foundations` و `#practice` | ✔ |
| مرجع MDN الأول | course | تبويب جديد + `noopener` | ✔ |
| مرجع MDN التاني | course | تبويب جديد + `noreferrer` | ✔ |
| زر ؟ | كل الصفحات | `contact.html` | ✔ |

## Frame target tests

كل تجربة عملتها من تحميل جديد لـ `course.html`.

| Link in session-card.html | target | Which frame changed? | Did the page title change? |
|---|---|---|---|
| Inside the frame | `_self` | الإطار الداخلي بس: صار فيه `courses.html`، والمعاينة حواليه ضلت | لا |
| Inside the preview | `_parent` | إطار المعاينة كله صار `schedule.html`، وصفحة الدورة ضلت ظاهرة | لا |
| Full page | `_top` | الصفحة كلها صارت `contact.html` | نعم، صار «مدار \| تواصل معنا» |

الصور: `screenshots/state-frame-self-1440.png` و `state-frame-parent-1440.png` و `state-frame-top-1440.png`.

## Screenshots

كل الصور بمجلد `screenshots/`، واسم كل صورة فيه اسم الصفحة والعرض.

- **الصفحات الخمسة (صفحة كاملة):** `index`، `courses`، `course`، `schedule`، `contact`، كل وحدة على `-1440` و`-834` و`-390` (مثلا `index-1440.png`).
- **الصفحتين المساعدتين** على عرض الإطار من جوا:
  - `widgets-preview-716.png` و`-734` و`-314`
  - `widgets-session-card-682.png` و`-700` و`-288`
- **تجارب الـ target:** `state-frame-self-1440.png` و`state-frame-parent-1440.png` و`state-frame-top-1440.png`.
- **حالات التمرير:**
  - `state-agenda-scrolled-1440.png`: صندوق اللقاءات متمرر، والعنوان الداكن ضل فوق.
  - `state-table-scrolled-390.png`: الجدول متمرر أفقيا جوا حاويته بس.
  - `state-fixed-help-390.png`: آخر الصفحة، وزر ؟ ثابت وما بيغطي آخر سطر.
- **صور أقدم إلي:** صور بأسماء `-1512` و`-768` و`-412` مقسمة لأجزاء (`part1`، `part2`، ...).

## noopener vs noreferrer

لما رابط يفتح بتبويب جديد، الصفحة الجديدة ممكن توصل لصفحتنا عن طريق `window.opener`، وتغيّرها لصفحة تانية (مثلا صفحة مزيفة) من غير ما ننتبه.
- **`noopener`:** بيقطع هاي العلاقة، فالصفحة الجديدة ما بتقدر توصل لصفحتنا. بس الموقع التاني لسا بيعرف إحنا جايين من وين (الـ Referer).
- **`noreferrer`:** بيعمل نفس حماية `noopener`، وكمان ما بيبعت للموقع التاني من وين جينا.

بالمتصفحات الجديدة `target="_blank"` لحاله صار يعطي حماية `noopener`، بس كتبتها عشان يكون الإشي واضح.
وعند الفتح بـ `file://` الـ Referer أصلا بيطلع فاضي، فالمقارنة الصح بتكون من Live Server.

## sticky vs fixed in this project

- **`fixed`:** زر المساعدة (؟). مكانه محسوب من الشاشة نفسها، فبيضل بنفس المكان تحت على الشمال حتى لو نزلنا بالصفحة.
- **`sticky`:**
  - بطاقة الملخص في `course.html` (`top: 24px`): بتنزل مع الصفحة عادي، ولما توصل لـ 24px من فوق بتلزق، وبتضل لازقة لحد ما يخلص العمود تبعها.
  - عنوان «اللقاءات القادمة» في `schedule.html` (`top: 0`): بيلزق فوق جوا الصندوق اللي فيه scroll، مش فوق الصفحة.
  - على التابلت والموبايل لغيت الـ sticky تبع الملخص، لأنه صار عمود واحد.

## Problems I faced

1. **Problem:** المحتوى بالصفحات كان أضيق من الـ header.
   **Cause:** حاطة `class="container"` على `<main>`، وجواها سكاشن عليها `container` كمان. كل `container` بيطرح 48px، فصار العرض أقل بالتنين.
   **Fix and how I verified it:** شلت `container` عن `<main>`، وخليته على السكاشن بس. بـ DevTools صار عرض المحتوى 1120px، نفس عرض الـ header (786 على التابلت و358 على الموبايل).

2. **Problem:** ما كنت عارفة كيف أظبط حجم الـ iframes، يعني إطار المعاينة جوا `course.html`، وإطار بطاقة الدرس جوا `preview.html`. المحتوى ما كان ظاهر كله جوا الإطار.
   **Cause:** الـ iframe ما بياخد ارتفاعه من المحتوى اللي جواه. إذا ما حددتله حجم، بياخد الحجم الافتراضي (300×150)، وهاد أصغر من المحتوى.
   **Fix and how I verified it:** حطيت `width: 100%` وارتفاع ثابت لكل إطار: `.preview` ‏320px (و390px على الموبايل لأن الروابط بتنزل لسطر جديد)، و`.lesson-frame` ‏190px. وحطيت `flex-wrap` على روابط البطاقة عشان ما تطلع برا الإطار. فتحت `course.html` على الديسكتوب والموبايل، وكل الروابط بالبطاقة ظاهرة جوا الإطار.

3. **Problem:** زر المساعدة (؟) ما كان يضل ثابت على الشاشة. كان يضل محطوط جوا السكشن، ولما أنزل بالصفحة يروح معه.
   **Cause:** كنت حاطة عليه `position: absolute`، والسكشن اللي هو جواه عليه `position: relative`. فالـ absolute بيحسب مكانه من السكشن مش من الشاشة.
   **Fix and how I verified it:** غيرته لـ `position: fixed` بالـ `shared.css`، هيك صار مكانه محسوب من الشاشة. نزلت لآخر الصفحة بكل الصفحات، والزر ضل بنفس المكان تحت على الشمال.

4. **Problem:** بترتيب الـ CSS: خلصت `shared.css`، بعدين عملت `index.html` وحطيت الستايل تبعها بـ `index.css`. لما رحت على الصفحات التانية، لقيت إنه في ستايلات من `index.css` بستخدمها كتير. لو حطيتها مثلا بـ `course.css` كمان، رح أكررها بأكتر من ملف.
   **Cause:** كنت حاطة ستايلات مشتركة بملف صفحة وحدة، مع إنه مكانها بالـ `shared.css`.
   **Fix and how I verified it:** رجعت نقلت هاي الستايلات لـ `shared.css`، وخليت بملف كل صفحة الإشي الخاص فيها بس. تأكدت إنه الصفحات اللي بتستخدمهم (جدول Shared components فوق) شكلها ما تغير بعد النقل.
