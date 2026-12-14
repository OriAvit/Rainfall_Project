# Team Rainfall — מטר

תרגיל בית 1 במעבדה במודלים אקולוגיים, סמסטר חורף התשפ״ז. מועד ההגשה 16.12.2026. מהנדס המערכת אורי אביטל.

מטר משווה את CHIRPS v3 RNL, ‏ERA5-Land ו־IMERG Final V07 למדידות תחנות באזורי חיטת בעל, בעונות שהבשילו בשנים 2001–2024.

## פתיחה והרצה

1. פתחו את [מחברת המחקר ב־Google Colab](https://colab.research.google.com/github/OriAvit/Rainfall_Project/blob/main/Rainfall_Wheat_Colab.ipynb). השאירו `RUN_MODE = "demo"` ובחרו `Runtime → Run all`. התא האחרון מציג את המפות וקישור לתוצרי ההרצה.
2. להדגמה עצמאית הורידו את `Rainfall_Dashboard.html` ופתחו אותו בדפדפן. בחרו אזור, תאריכים, קנה מידה ומדד כדי להשוות בין המוצרים. מפת הרחובות נטענת כשהחיבור זמין. גבולות האזורים ומפת הבסיס כלולים בקובץ.
3. `rainfall_demo_outputs.zip` מכיל את הטבלאות, המפות והדשבורד מריצת ההדגמה. הנתונים בו סינתטיים. מצב `research` דורש פרויקט Earth Engine מורשה והגדרת `EE_PROJECT`. את שכבת האחוזים של GMIA v5 מורידים מ־[FAO AQUASTAT](https://www.fao.org/aquastat/en/geospatial-information/global-maps-irrigated-areas/latest-version/) ומגדירים את הנתיב לקובץ ה־ASC ב־`IRRIGATION_RASTER`, או שומרים את ה־ZIP המקורי בתיקיית `raw` כפי שמוסבר במחברת.

## חיפוש ספרות ויצירת תשובה

בלשונית **חיפוש מאמרים** אפשר לחפש בעברית ובאנגלית בשבע רשומות, לראות תמציות עם הפניות ולפתוח את הרשומות בחיפוש Google Scholar. ליצירת תשובה עם מודל מקומי, הפעילו את Ollama עם מודל מותקן והריצו משורש המאגר:

```bash
python source/serve_rag.py --model MODEL_NAME
```

החליפו את `MODEL_NAME` בשם שמופיע ב־`ollama list` ופתחו את [מסך הספרות המקומי](http://127.0.0.1:8765/#literature). השרת מוסר למודל את השאלה ואת הקטעים שנשלפו ומוודא שמזהי ההפניות בתשובה שייכים לקטעים האלה.

## דוח ההגשה

[דוח להגשה (PDF)](HW1_TeamRainfall.pdf) · [גרסה לעריכה (Word)](HW1_TeamRainfall.docx)
