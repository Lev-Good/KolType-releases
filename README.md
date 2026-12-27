<div dir="rtl">

# KolType – הקלדה קולית אופליין בעברית ל־Windows

עומדים בכל תיבת טקסט, לוחצים על המיקרופון ליד השעון ומדברים. הטקסט נכתב שם, ובתיבת חיפוש גם מופעל החיפוש. הזיהוי נעשה כולו במחשב, בלי אינטרנט.

**[להורדת קובץ ההתקנה, גרסה 1.9.3](https://raw.githubusercontent.com/Lev-Good/KolType-releases/main/KolType-Setup.exe)**

**גיטהאב חסום אצלכם?** אותו קובץ נמצא גם ב־Google Drive. מעתיקים את הכתובת לדפדפן ומוחקים ממנה את הכוכביות:

`https://drive.google.com/file/d/1tpzaljisd8q*****NjTr_1XOaS6xqXkUGmfMR/view`

## התקנה
1. מורידים את `KolType-Setup.exe` מהקישור שלמעלה ומפעילים. אין צורך בהרשאות מנהל.
2. אם Windows מציג אזהרה: "מידע נוסף" ← "הפעל בכל זאת".
3. בוחרים מנוע זיהוי, והוא יורד פעם אחת. אם מקור ההורדה חסום בסינון, התוכנה עוברת לבד למקור אחר: Hugging Face, גיטהאב ו־Google Drive. מי שיודע שהראשונים חסומים אצלו מדליק במסך ההכנה "להוריד קודם מ־Google Drive".

## מה עוד יש
- מילון תורני: מתקן מונחים, ראשי תיבות ודפים, ומחזיר לכתיב הרגיל מילים שנאמרו בהגייה ישיבתית. שיעור כזה עדיין דורש הגהה, ויידיש אינה נתמכת. אפשר לכבות
- מילון אישי, שלומד גם מתיקונים שלך (באישורך)
- זיהוי דוברים לפי שם בהקלטות הבאות. כבוי כברירת מחדל, והקולות נשמרים מוצפנים במחשב בלבד
- הקלטת פגישות: המיקרופון יחד עם הקול של המחשב, ותמלול שמסמן "אני" ו"הצד השני"
- תמלול של קובצי הקלטה ווידאו, עם חותמות זמן, ושמירה כטקסט, מסמך Word או כתוביות (SRT)
- התמלולים נשמרים במחשב, עם חיפוש בכולם. תמלול שנעצר ממשיך מאותו מקום
- נגן צמוד לטקסט: לחיצה כפולה על מילה בתמלול משמיעה אותה
- הפרדת דוברים בתמלול: רכיב לבחירה, 69 מ"ב
- היסטוריית הכתבות. נשמרת רק במחשב, ואפשר לכבות
- הסרת מילות מילוי, לבחירה
- עדכון אוטומטי מגרסה 1.4: בדיקה פעם ביום מול המאגר הזה, ואפשר לכבות. מי שהתקין גרסה קודמת מתקין את הגרסה החדשה פעם אחת ידנית.

דרישות: Windows 10 או 11 של 64 סיביות, ומיקרופון.

## כל מקורות ההורדה חסומים במחשב?
מורידים במחשב אחר את אחד הקבצים, מעבירים, ובוחרים בתוכנה "יש לי כבר את הקובץ…":
- [המנוע המהיר, 0.7 ג'יגה](https://huggingface.co/thewh1teagle/parakeet-tdt-0.6b-v3-he/resolve/003720491ed0d2699a4c9e204b9ca19d6f1fe8a1/parakeet-tdt-0.6b-v3-he.q8_0.gguf)
- [המנוע המדויק, 1.6 ג'יגה](https://huggingface.co/ivrit-ai/whisper-large-v3-turbo-ggml/resolve/2130c78e4a9cb4914cc4df91a1c3031407789705/ggml-model.bin)

אותם קבצים ב־Google Drive (מוחקים את הכוכביות מהכתובת):
- המנוע המהיר: `https://drive.google.com/file/d/1QRMYB8V8n3a*****tVGXgLd4dDgEN1hbU0pN6/view`
- המנוע המדויק: `https://drive.google.com/file/d/11un_bS5GfNz*****IHUYxoPvuJdDy3GWJ3MlJ/view`

## התיקייה `models`
עותק מדויק של המודלים, מחולק לחלקים של 90 מ"ב. התוכנה מורידה ומחברת אותם לבד כשהמקור הראשי חסום. **אין למחוק או לשנות את הקבצים האלה.**

| תיקייה | מקור | רישיון |
|---|---|---|
| `fast` | [thewh1teagle/parakeet-tdt-0.6b-v3-he](https://huggingface.co/thewh1teagle/parakeet-tdt-0.6b-v3-he), על בסיס [NVIDIA Parakeet TDT 0.6b v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) | [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) |
| `accurate` | [ivrit-ai/whisper-large-v3-turbo-ggml](https://huggingface.co/ivrit-ai/whisper-large-v3-turbo-ggml), על בסיס OpenAI Whisper | [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| `speakers` | רכיב הפרדת הדוברים: [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), [ONNX Runtime](https://github.com/microsoft/onnxruntime), [pyannote segmentation 3.0](https://huggingface.co/pyannote/segmentation-3.0), NVIDIA NeMo TitaNet-S | Apache-2.0, ‏MIT, ‏MIT, ‏[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). הנוסחים המלאים בתוך הקובץ |

המודלים `fast` ו־`accurate` לא שונו, רק חולקו לחלקים. מודלי הדוברים הומרו לפורמט ONNX בידי פרויקט sherpa-onnx.

## זכויות
מאגר זה מכיל קובצי הפצה בלבד. פיתוח: [לב טוב דיגיטל](https://digital.levtov.uk/).<br>
© 2026 לב טוב דיגיטל. כל הזכויות שמורות. המודלים שייכים ליוצריהם ומופצים ברישיונות שלהם, כמפורט למעלה.

</div>
