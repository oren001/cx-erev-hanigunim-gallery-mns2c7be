# ערב הניגונים - גלריית זיכרונות
## Evening of Songs - Memory Gallery

A beautiful, responsive web gallery for showcasing photos and videos from special singing evenings. Features a hero video player and dynamic media gallery with lightbox viewing.

---

## 🎵 תכונות עיקריות / Key Features

- **וידאו ראשי** - נגן וידאו מרכזי עם השיר המלא של הקבוצה
- **גלריית מדיה דינמית** - תמונות וסרטונים באיכות גבוהה
- **תצוגת Lightbox** - צפייה במסך מלא בכל תמונה או וידאו
- **עיצוב רספונסיבי** - מותאם למובייל ושולחן עבודה
- **תמיכה מלאה בעברית** - כיווניות RTL וטיפוגרפיה עברית אלגנטית
- **שיתוף WhatsApp** - תצוגה מקדימה מושכת בשיתוף
- **טעינה עצלה** - ביצועים מהירים
- **אנימציות בגלילה** - חוויית משתמש מלוטשת

---

## 🚀 התקנה מהירה / Quick Setup

### שלב 1: הורדת הפרויקט
```bash
git clone <repository-url>
cd erev-hanigonim
```

### שלב 2: הכנת התוכן שלך
1. העלה את הסרטון הראשי שלך ל-Google Drive, YouTube, או Vimeo
2. צור אלבום Google Photos עם כל התמונות והסרטונים
3. שתף את האלבום כ-"ציבורי" או עם קישור

### שלב 3: קונפיגורציה
פתח את הקובץ `index.html` וערוך את המשתנים הבאים:

#### עריכת הסרטון הראשי (שורות 340-345 בקירוב)
```javascript
const heroVideoConfig = {
  url: 'YOUR_VIDEO_URL_HERE',  // החלף בקישור לסרטון שלך
  poster: 'YOUR_POSTER_IMAGE_URL',  // תמונת תצוגה מקדימה
  title: 'שיר הקבוצה המלא'  // כותרת הסרטון
};
```

#### עריכת הגלריה (שורות 350-380 בקירוב)
```javascript
const galleryItems = [
  {
    type: 'image',
    thumbnail: 'URL_לתמונה_ממוזערת',
    full: 'URL_לתמונה_מלאה',
    alt: 'תיאור התמונה',
    caption: 'כיתוב (אופציונלי)'
  },
  {
    type: 'video',
    thumbnail: 'URL_לתמונת_תצוגה_מקדימה',
    videoUrl: 'URL_לסרטון',
    alt: 'תיאור הסרטון',
    caption: 'כיתוב (אופציונלי)'
  },
  // הוסף עוד פריטים...
];
```

### שלב 4: התאמה אישית של מטא-תגים (שורות 5-25 בקירוב)
```html
<title>ערב הניגונים - גלריית זיכרונות</title>
<meta name="description" content="התיאור שלך כאן">
<meta property="og:title" content="הכותרת שתופיע בשיתוף">
<meta property="og:description" content="התיאור שיופיע בשיתוף">
<meta property="og:image" content="URL_לתמונה_לשיתוף">
```

---

## 📸 איך להשיג קישורי Google Photos / Getting Google Photos Links

### שיטה 1: קישורים ישירים (מומלץ)
1. פתח את אלבום Google Photos שלך
2. לחץ על תמונה
3. לחץ על שלוש הנקודות (⋮) ובחר "Get link" / "קבל קישור"
4. העתק את הקישור
5. להמרה לקישור ישיר, החלף את הסוף של הURL:
   - מ: `https://photos.app.goo.gl/xxxxx`
   - ל: הקישור המלא שמתקבל אחרי פתיחה + `=w2048` בסוף

### שיטה 2: שיתוף אלבום
1. פתח את האלבום
2. לחץ על "Share" / "שתף"
3. הפעל "Create link" / "צור קישור"
4. העתק את הקישור לאלבום
5. תוכל להטמיע כ-iframe או להשתמש בGoogle Photos API

### שיטה 3: הורדה והעלאה (הכי פשוט)
1. הורד את כל התמונות מGoogle Photos
2. העלה אותן ל-Cloudflare Images, Imgur, או שירות אחסון תמונות אחר
3. השתמש בקישורים הישירים

---

## 🎨 התאמה אישית של עיצוב / Design Customization

### שינוי צבעים (שורות 30-50 בקירוב)
```css
:root {
  --primary-color: #2d5a8c;      /* כחול עמוק */
  --secondary-color: #e67e22;    /* כתום חם */
  --accent-color: #f39c12;       /* זהב */
  --background-color: #f8f9fa;   /* רקע בהיר */
  --text-color: #2c3e50;         /* טקסט כהה */
  --card-bg: #ffffff;            /* רקע כרטיסים */
}
```

### שינוי גופנים
הפרויקט משתמש ב-Google Fonts (Rubik). לשינוי:
```html
<link href="https://fonts.googleapis.com/css2?family=YOUR-FONT&display=swap" rel="stylesheet">
```
ועדכן ב-CSS:
```css
body {
  font-family: 'YOUR-FONT', sans-serif;
}
```

### שינוי פריסת הגלריה
```css
.gallery-grid {
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  /* שנה את 250px למידה רצויה אחרת */
  gap: 1.5rem;
}
```

---

## 🌐 פריסה / Deployment

### Cloudflare Pages (מומלץ)
1. התחבר ל-Cloudflare Dashboard
2. עבור ל-Pages
3. לחץ "Create a project"
4. חבר את ה-Git repository או העלה ישירות
5. הגדרות build:
   - Framework preset: None
   - Build command: (השאר ריק)
   - Build output directory: /
6. Deploy!

### GitHub Pages
1. העלה את הקבצים ל-GitHub repository
2. Settings → Pages
3. בחר branch (בדרך כלל `main`)
4. שמור
5. האתר יהיה זמין ב-`https://username.github.io/repo-name`

### Netlify
1. גרור ושחרר את תיקיית הפרויקט ל-Netlify
2. או: התחבר ל-Git repository
3. Deploy!

### Vercel
```bash
npm i -g vercel
vercel
```

---

## 📱 אופטימיזציה למובייל / Mobile Optimization

הפרויקט כבר מותאם למובייל, אבל הנה כמה טיפים:

1. **דחוס תמונות**: השתמש ב-TinyPNG או ImageOptim לפני העלאה
2. **גודל תמונות ממוזערות**: 400x400px מספיק
3. **גודל תמונות מלאות**: 1920x1080px מקסימום
4. **פורמט**: השתמש ב-WebP במקום JPG לחיסכון בגודל
5. **סרטונים**: דחוס סרטונים עם HandBrake (H.264, 720p)

---

## 🔧 פתרון בעיות / Troubleshooting

### הסרטון לא מתנגן
- ודא שהקישור לסרטון תקין ונגיש
- נסה פורמט וידאו אחר (MP4 עובד הכי טוב)
- בדוק שהשרת מאפשר CORS

### תמונות לא נטענות
- ודא שהקישורים תקינים (פתח בטאב חדש)
- בדוק שהתמונות פומביות ונגישות
- ודא שאין בעיות CORS

### הגלריה ריקה
- פתח את Console (F12) וחפש שגיאות
- ודא שמערך `galleryItems` מלא בנתונים
- בדוק שהקוד JavaScript רץ אחרי טעינת ה-DOM

### בעיות RTL
- ודא ש-`dir="rtl"` מוגדר ב-`<html>`
- בדוק ש-`lang="he"` מוגדר
- אם יש בעיות עיצוב, הוסף `direction: rtl` ידנית ל-CSS

### שיתוף WhatsApp לא עובד
- ודא שכל תגי ה-`og:` מלאים
- התמונה ל-`og:image` חייבת להיות URL מלא (לא יחסי)
- התמונה צריכה להיות לפחות 200x200px
- השתמש ב-WhatsApp Debugger לבדיקה

---

## 🎯 שימושים מומלצים / Recommended Uses

- ערבי שירה משפחתיים
- אירועי חברים
- מפגשי בוגרים
- חגיגות קהילתיות
- אירועים תרבותיים
- תיעוד טיולים קבוצתיים
- גלריות אישיות

---

## 📄 רישיון / License

MIT License - חופשי לשימוש אישי ומסחרי.

---

## 💡 תמיכה / Support

נתקלת בבעיה? יש רעיון לשיפור?
- פתח Issue ב-GitHub
- שלח Pull Request
- צור קשר עם המפתח

---

## 🙏 תודות / Credits

נבנה עם ❤️ עבור ערבי שירה מיוחדים
Built with ❤️ for special singing evenings

---

**גרסה / Version:** 1.0.0
**עדכון אחרון / Last Updated:** 2024