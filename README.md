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

## The five scenes

| scene | what is compared | where the world model is |
|---|---|---|
| A wing breaks in flight (two scenes, 40 % and 55 % of the wing lost) | the standard autopilot alone against a detector with recovery and landing rules | not used: the detector is a small linear model and the rules are hand-written |
| 1,024 futures at every moment | a planner that uses the world model against the standard autopilot, in a combined manoeuvre | inside the control loop, five times a second |
| A 40 NM race with wind (two scenes) | three flight plans flown by the same autopilot | before the flight only: it chooses the altitude and the speeds |

## What the results say, and what they do not

- **Mission planning (tested on cases held out from development):** the plan chosen with the world model reached a
  point 40 NM away faster than the base plan in 12 of 12 cases, by 17 % on average, and came within 5 seconds
  (0.4 %) of a direct search of 466 flights in the simulator itself. In half of the cases the whole gain is a faster
  cruise speed at the start altitude, which a pilot could choose without any model. The faster flight burns more
  fuel, and the planner was given the true wind with no forecast error.
- **The planner as an autopilot:** faster than the standard autopilot in calm air, worse in turbulence. Tried on
  development scenarios only.
- **Wing break:** with 30 % to 55 % of a wing lost, 80 of 80 flights ended in a touchdown with the detector and
  the rules, against 5 of 80 with the autopilot alone. This scene uses no world model. The damage model is not
  validated against a real aircraft, and the terrain is flat with no obstacles.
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

## חמש הסצנות

- **כנף נשברת בטיסה** (שתי סצנות): טייס אוטומטי רגיל לבדו מול גלאי וחוקי התאוששות ונחיתה. מודל העולם לא משתתף.
- **1,024 עתידים בכל רגע:** מתכנן שמשתמש במודל העולם מול הטייס האוטומטי הרגיל. מודל העולם נמצא בתוך לולאת הבקרה.
- **מרוץ של 40 מייל ימי עם רוח** (שתי סצנות): שלוש תוכניות טיסה שאותו טייס אוטומטי מבצע. מודל העולם בוחר את
  התוכנית לפני הטיסה.

## מה התוצאות אומרות, ומה לא

- **תכנון משימה:** התוכנית שנבחרה עם מודל העולם הייתה מהירה מתוכנית הבסיס ב-12 מתוך 12 מקרי מבחן, ב-17 אחוז
  בממוצע, ורחוקה 5 שניות מחיפוש ישיר של 466 טיסות בסימולטור. בחצי מהמקרים כל היתרון הוא מהירות שיוט גבוהה
  יותר, שטייס יכול לבחור גם בלי מודל. הטיסה המהירה צורכת יותר דלק, והמתכנן קיבל את הרוח האמיתית.
- **המתכנן כטייס אוטומטי:** מהיר מהטייס האוטומטי הרגיל באוויר שקט, ופחות טוב ממנו בטורבולנציה.
- **שבירת כנף:** באובדן של 30 עד 55 אחוז מהכנף, 80 מתוך 80 טיסות הסתיימו בנגיעה בקרקע עם המנגנון, מול 5 מתוך
  80 עם הטייס האוטומטי לבדו. הסצנה הזו לא משתמשת במודל עולם.
- **מודל העולם במצבי חירום:** כל השימושים נכשלו, כי המודל מדמיין מטוס פגוע כאילו הוא תקין.
- **מודל שפה על טלמטריה:** קיים קו בסיס בלבד. החיבור המאומן בין מודל העולם למודל שפה לא נבנה.
- **הסימולטור** לא אומת מול נתוני טיסה של פייפר אמיתי.

## זכויות

כל הזכויות שמורות. החומר מפורסם לצפייה בלבד. ראו `LICENSE.md`.

</div>
