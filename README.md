# A learned world model around a Piper PA-28 simulator: demonstration and technical report

**Open the demonstration:** https://cohyos.github.io/pa28-world-model-demo/

**Read the technical report (Hebrew):** https://cohyos.github.io/pa28-world-model-demo/report.html
(the same report is the last tab inside the demonstration page)

Everything shown here is a result of computer simulation. Nothing was tested in a real aircraft.

## What this is

A research project built a six-degree-of-freedom flight simulator of a Piper PA-28-180 (on the open-source JSBSim
library), learned a "world model" of the aircraft from its normal flight, and tested several uses of that model.
This repository holds the public demonstration of the results and the technical report. The source code of the
simulator and of the models is not part of it.

The demonstration page replays flights that were recorded from the simulator. It does not run a simulation while
you watch: the browser draws the aircraft in 3D from the recorded numbers, so you can pause, scrub, change the view
and compare the control commands of each aircraft.

## The seven scenes

| scene | what is compared | where the world model is |
|---|---|---|
| A wing breaks in flight (two scenes, 40 % and 55 % of the wing lost) | the standard autopilot alone against a detector with recovery and landing rules | not used: the detector is a small linear model and the rules are hand-written |
| 1,024 futures at every moment | a planner that uses the world model against the standard autopilot, in a combined manoeuvre | inside the control loop, five times a second |
| A 40 NM race with wind (two scenes) | three flight plans flown by the same autopilot | before the flight only: it chooses the altitude and the speeds |
| Re-planning in flight (two scenes: a wrong wind forecast, and a wind that changes on the way) | four plans in the same wind: the base plan, the same altitude at the fastest allowed speed, one plan made from the forecast, and re-planning with the wind measured on board; every aircraft shows the forecast wind against the measured wind | before the flight and during it: the same performance map is searched again every minute |

## What the results say, and what they do not

- **Mission planning (tested on cases held out from development):** the plan chosen with the world model reached a
  point 40 NM away faster than the base plan in 12 of 12 cases, by 17 % on average, and came within 5 seconds
  (0.4 %) of a direct search of 466 flights in the simulator itself. In half of the cases the whole gain is a faster
  cruise speed at the start altitude, which a pilot could choose without any model. The faster flight burns more
  fuel, and the planner was given the true wind with no forecast error.
- **How to read that 17 %:** the winds of those cases are far stronger than an ordinary day's (the wind along the
  leg changes by 25 to 47 kt between 2,000 and 9,000 ft; cases built from the literature have 1 to 16 kt), and the
  base plan flies at 105 kt by definition. A later test on winds built from the literature added a control aircraft
  that stays at the start altitude and only flies at the fastest allowed speed: it beat the base plan by 156 s,
  the world model's plan by 158 s. What the model added beyond speed was 3 s on average, most of it from one case.
- **Re-planning in flight (tested on 18 held-out cases, 126 flights): a negative result.** With a wind forecast
  wrong by 4 to 8 kt, or a wind that changes on the way, the re-planner never replaced its plan, and no difference was
  measured between the plan made from the wrong forecast and the plan made with the true wind. On winds built from
  the literature (and three assumptions of ours) a 40 NM leg gave re-planning nothing to improve. This does not show
  re-planning is useless in general; a longer leg, a wider altitude band or stronger winds would exercise it.
- **The planner as an autopilot:** faster than the standard autopilot in calm air, worse in turbulence. Tried on
  development scenarios only.
- **Wing break:** with 30 % to 55 % of a wing lost, 80 of 80 flights ended in a touchdown with the detector and
  the rules, against 5 of 80 with the autopilot alone. This scene uses no world model. The damage model is not
  validated against a real aircraft, and the terrain is flat with no obstacles. The test did not check the
  aircraft's never-exceed speed (148 kt): 18 of those 80 saved flights went above it at some point (none at 30 %
  and 40 % loss, 10 of 16 at 55 %; up to 178 kt), which in a real aircraft could damage the structure.
- **Emergencies with the world model:** every use of the world model in an emergency failed, because a model
  trained on normal flight only imagines a damaged aircraft as a healthy one.
- **Language model on telemetry:** only a baseline exists (two local language models, not trained on this data).
  They read computed summaries well and do not detect faults. The trained link between the world model and a
  language model has not been built.
- **The simulator** is not validated against flight data of a real PA-28.

The technical report gives the simulator's structure and data sources, the approach and what the literature says,
the run-time chain of every scene, a table of what was implemented with its status, and what remains to be shown.

## Files

- `index.html`: the demonstration page, one self-contained file (the recorded flights and the report are inside).
- `report.html`: the technical report on its own.
- `LICENSE.md`, `THIRD-PARTY-NOTICES.md`: rights and third-party notices.

## Rights

All rights reserved. The material is published for viewing only; see `LICENSE.md`.

---

<div dir="rtl">

# מודל עולם נלמד סביב סימולטור של פייפר PA-28: הדגמה ודוח טכני

**לפתיחת ההדגמה:** https://cohyos.github.io/pa28-world-model-demo/

**לדוח הטכני:** https://cohyos.github.io/pa28-world-model-demo/report.html
(אותו דוח נמצא גם בלשונית האחרונה בתוך דף ההדגמה)

כל מה שמוצג כאן הוא תוצאה של סימולציה במחשב. שום דבר לא נבדק במטוס אמיתי.

## מה יש כאן

פרויקט מחקר בנה סימולטור טיסה של פייפר PA-28-180, למד ממנו "מודל עולם" של טיסה תקינה, ובדק כמה שימושים במודל.
המאגר הזה מכיל את ההדגמה הפומבית של התוצאות ואת הדוח הטכני. קוד המקור של הסימולטור ושל המודלים אינו חלק ממנו.

דף ההדגמה מנגן טיסות שהוקלטו מהסימולטור. הוא לא מריץ סימולציה בזמן הצפייה: הדפדפן מצייר את המטוס בתלת-ממד
מתוך המספרים שהוקלטו, ולכן אפשר לעצור, להריץ אחורה, להחליף זווית צפייה ולהשוות את הפקודות של כל מטוס.

## שבע הסצנות

- **כנף נשברת בטיסה** (שתי סצנות): טייס אוטומטי רגיל לבדו מול גלאי וחוקי התאוששות ונחיתה. מודל העולם לא משתתף.
- **1,024 עתידים בכל רגע:** מתכנן שמשתמש במודל העולם מול הטייס האוטומטי הרגיל. מודל העולם נמצא בתוך לולאת הבקרה.
- **מרוץ של 40 מייל ימי עם רוח** (שתי סצנות): שלוש תוכניות טיסה שאותו טייס אוטומטי מבצע. מודל העולם בוחר את
  התוכנית לפני הטיסה.
- **תכנון מחדש בטיסה** (שתי סצנות: תחזית רוח שגויה, ורוח שמשתנה בדרך): ארבע תוכניות באותה רוח. לכל מטוס מוצגת
  הרוח שהתחזית נתנה מול הרוח שהוא מודד.

## מה התוצאות אומרות, ומה לא

- **תכנון משימה:** התוכנית שנבחרה עם מודל העולם הייתה מהירה מתוכנית הבסיס ב-12 מתוך 12 מקרי מבחן, ב-17 אחוז
  בממוצע, ורחוקה 5 שניות מחיפוש ישיר של 466 טיסות בסימולטור. בחצי מהמקרים כל היתרון הוא מהירות שיוט גבוהה
  יותר, שטייס יכול לבחור גם בלי מודל. הטיסה המהירה צורכת יותר דלק, והמתכנן קיבל את הרוח האמיתית.
- **איך לקרוא את ה-17 אחוז:** הרוחות במקרים האלה חזקות בהרבה מיום רגיל, ותוכנית הבסיס טסה ב-105 קשר לפי הגדרה.
  במבחן מאוחר יותר, עם רוחות שנבנו לפי הספרות, מטוס ביקורת שנשאר בגובה ההתחלה ורק טס במהירות המרבית המותרת היה
  מהיר מתוכנית הבסיס ב-156 שניות, והתוכנית של מודל העולם ב-158. מה שהמודל הוסיף מעבר למהירות: 3 שניות בממוצע,
  רובן ממקרה אחד.
- **תכנון מחדש בטיסה (18 מקרי מבחן, 126 טיסות): תוצאה שלילית.** עם תחזית רוח שגויה ב-4 עד 8 קשר, או רוח שמשתנה
  בדרך, התכנון מחדש לא החליף תוכנית אפילו פעם אחת, ולא נמדד הבדל בין תוכנית לפי התחזית השגויה לתוכנית עם הרוח
  האמיתית. ברוחות שנבנו לפי הספרות (ולפי שלוש הנחות שלנו) התכנון מחדש לא מצא מה לשפר בדרך של 40 מייל ימי. זה
  לא מראה שהוא חסר תועלת באופן כללי.
- **המתכנן כטייס אוטומטי:** מהיר מהטייס האוטומטי הרגיל באוויר שקט, ופחות טוב ממנו בטורבולנציה.
- **שבירת כנף:** באובדן של 30 עד 55 אחוז מהכנף, 80 מתוך 80 טיסות הסתיימו בנגיעה בקרקע עם המנגנון, מול 5 מתוך
  80 עם הטייס האוטומטי לבדו. הסצנה הזו לא משתמשת במודל עולם. המבחן לא בדק את המהירות המרבית המותרת למטוס
  (148 קשר): 18 מתוך 80 הטיסות שניצלו עברו אותה בשלב כלשהו (עד 178 קשר), ובמטוס אמיתי זה עלול לפגוע במבנה.
- **מודל העולם במצבי חירום:** כל השימושים נכשלו, כי המודל מדמיין מטוס פגוע כאילו הוא תקין.
- **מודל שפה על טלמטריה:** קיים קו בסיס בלבד. החיבור המאומן בין מודל העולם למודל שפה לא נבנה.
- **הסימולטור** לא אומת מול נתוני טיסה של פייפר אמיתי.

## זכויות

כל הזכויות שמורות. החומר מפורסם לצפייה בלבד. ראו `LICENSE.md`.

</div>
