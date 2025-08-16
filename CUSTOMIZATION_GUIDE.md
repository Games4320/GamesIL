# מדריך התאמה אישית 🎨

מדריך מפורט להתאמה אישית של דף השרת שלכם.

## 📝 עדכון תוכן בסיסי

### 1. עדכון כותרת הדף
```html
<!-- בקובץ index.html, שורה 6 -->
<title>שם השרת שלך - שרת מיינקראפט ישראל</title>
```

### 2. עדכון לוגו וכותרת
```html
<!-- בקובץ index.html, שורות 25-28 -->
<div class="nav-logo">
    <i class="fas fa-cube"></i>
    <span>שם השרת שלך</span>
</div>
```

### 3. עדכון כתובת השרת
```html
<!-- בקובץ index.html, שורה 108 -->
<code>your-server-address.com</code>
```

### 4. עדכון סטטיסטיקות
```html
<!-- בקובץ index.html, שורות 45-65 -->
<div class="hero-stats">
    <div class="stat">
        <i class="fas fa-users"></i>
        <span class="stat-number">מספר השחקנים שלך</span>
        <span class="stat-label">שחקנים רשומים</span>
    </div>
    <div class="stat">
        <i class="fas fa-clock"></i>
        <span class="stat-number">שעות הפעילות</span>
        <span class="stat-label">זמינות</span>
    </div>
    <div class="stat">
        <i class="fas fa-star"></i>
        <span class="stat-number">הדירוג שלך</span>
        <span class="stat-label">דירוג ממוצע</span>
    </div>
</div>
```

## 🎨 התאמת צבעים

### 1. שינוי צבעים ראשיים
```css
/* בקובץ styles.css, הוסף בתחילת הקובץ */
:root {
    --primary-color: #667eea;      /* צבע ראשי */
    --secondary-color: #764ba2;    /* צבע משני */
    --accent-color: #ff6b6b;       /* צבע דגש */
    --text-color: #333;            /* צבע טקסט */
    --background-color: #f8f9fa;   /* צבע רקע */
    --success-color: #28a745;      /* צבע הצלחה */
    --warning-color: #ffc107;      /* צבע אזהרה */
    --danger-color: #dc3545;       /* צבע סכנה */
}
```

### 2. דוגמאות צבעים מומלצות

#### תמה כחולה (ברירת מחדל)
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #ff6b6b;
}
```

#### תמה ירוקה
```css
:root {
    --primary-color: #28a745;
    --secondary-color: #20c997;
    --accent-color: #fd7e14;
}
```

#### תמה אדומה
```css
:root {
    --primary-color: #dc3545;
    --secondary-color: #fd7e14;
    --accent-color: #6f42c1;
}
```

#### תמה סגולה
```css
:root {
    --primary-color: #6f42c1;
    --secondary-color: #e83e8c;
    --accent-color: #20c997;
}
```

## 👥 עדכון פרטי הצוות

### 1. מבנה חבר צוות
```html
<div class="team-member">
    <div class="member-avatar">
        <i class="fas fa-crown"></i>  <!-- או אייקון אחר -->
    </div>
    <h3>שם המנהל</h3>
    <p>תיאור התפקיד והאחריות</p>
    <div class="member-tags">
        <span class="tag admin">מנהל</span>
        <span class="tag tech">טכני</span>
    </div>
</div>
```

### 2. אייקונים זמינים
```html
<!-- אייקונים למיני-מנהלים -->
<i class="fas fa-crown"></i>      <!-- מנהל ראשי -->
<i class="fas fa-shield-alt"></i> <!-- מנהל אבטחה -->
<i class="fas fa-tools"></i>      <!-- צוות טכני -->
<i class="fas fa-users"></i>      <!-- מנהל קהילה -->
<i class="fas fa-star"></i>       <!-- מנהל אירועים -->
<i class="fas fa-heart"></i>      <!-- מנהל תמיכה -->
```

### 3. תגיות צוות
```css
/* צבעי תגיות */
.tag.admin { background: #dc3545; }      /* מנהל - אדום */
.tag.moderator { background: #fd7e14; }  /* מנהל - כתום */
.tag.tech { background: #20c997; }       /* טכני - ירוק */
.tag.community { background: #6f42c1; }  /* קהילה - סגול */
.tag.events { background: #ffc107; }     /* אירועים - צהוב */
.tag.support { background: #17a2b8; }    /* תמיכה - כחול */
```

## 📅 עדכון אירועים

### 1. מבנה אירוע
```html
<div class="event-card">
    <div class="event-date">
        <span class="day">15</span>
        <span class="month">דצמ</span>
    </div>
    <div class="event-content">
        <h3>שם האירוע</h3>
        <p>תיאור מפורט של האירוע</p>
        <div class="event-time">
            <i class="fas fa-clock"></i>
            <span>20:00</span>
        </div>
    </div>
</div>
```

### 2. סוגי אירועים נפוצים
```html
<!-- טורניר PvP -->
<h3>טורניר PvP</h3>
<p>טורניר קרבות שחקן נגד שחקן עם פרסים מדהימים!</p>

<!-- בנייה קהילתית -->
<h3>בניית עיר</h3>
<p>אירוע בנייה קהילתי - בואו לבנות יחד עיר מדהימה!</p>

<!-- ציד מפלצות -->
<h3>ציד מפלצות</h3>
<p>אירוע ציד מפלצות מיוחד עם בוסים חזקים ופרסים!</p>

<!-- אירוע כלכלי -->
<h3>יריד מסחר</h3>
<p>יריד מסחר גדול עם הנחות מיוחדות ופריטים נדירים!</p>

<!-- אירוע חגיגי -->
<h3>חגיגת יום הולדת</h3>
<p>חגיגת יום הולדת לשרת עם מתנות ופעילויות מיוחדות!</p>
```

## 🔗 עדכון קישורים

### 1. רשתות חברתיות
```html
<!-- בקובץ index.html, שורות 280-285 -->
<div class="social-links">
    <a href="https://discord.gg/your-server"><i class="fab fa-discord"></i></a>
    <a href="https://facebook.com/your-server"><i class="fab fa-facebook"></i></a>
    <a href="https://instagram.com/your-server"><i class="fab fa-instagram"></i></a>
    <a href="https://youtube.com/your-channel"><i class="fab fa-youtube"></i></a>
    <a href="https://tiktok.com/@your-server"><i class="fab fa-tiktok"></i></a>
</div>
```

### 2. פרטי קשר
```html
<!-- בקובץ index.html, שורות 295-299 -->
<ul>
    <li><i class="fas fa-envelope"></i> your-email@domain.com</li>
    <li><i class="fas fa-phone"></i> 054-1234567</li>
    <li><i class="fab fa-discord"></i> Discord: YourServerName</li>
    <li><i class="fab fa-whatsapp"></i> WhatsApp: 054-1234567</li>
</ul>
```

## 📱 התאמה למובייל

### 1. גודלי גופנים למובייל
```css
@media (max-width: 768px) {
    .hero-title {
        font-size: 2.5rem;  /* במקום 3.5rem */
    }
    
    .section-title {
        font-size: 2rem;    /* במקום 2.5rem */
    }
    
    .step-content h3 {
        font-size: 1.1rem;  /* במקום 1.3rem */
    }
}
```

### 2. מרווחים למובייל
```css
@media (max-width: 768px) {
    section {
        padding: 3rem 0;  /* במקום 5rem 0 */
    }
    
    .container {
        padding: 0 15px;  /* במקום 0 20px */
    }
}
```

## 🎯 הוספת תכונות חדשות

### 1. הוספת ספירה לאחור לאירוע
```html
<!-- הוסף לפני האירועים -->
<div class="countdown-section">
    <h3>האירוע הבא מתחיל בעוד:</h3>
    <div class="countdown">
        <div class="countdown-item">
            <span class="number" id="days">00</span>
            <span class="label">ימים</span>
        </div>
        <div class="countdown-item">
            <span class="number" id="hours">00</span>
            <span class="label">שעות</span>
        </div>
        <div class="countdown-item">
            <span class="number" id="minutes">00</span>
            <span class="label">דקות</span>
        </div>
        <div class="countdown-item">
            <span class="number" id="seconds">00</span>
            <span class="label">שניות</span>
        </div>
    </div>
</div>
```

### 2. הוספת טופס הרשמה
```html
<!-- הוסף בסוף הדף -->
<section class="register">
    <div class="container">
        <h2>הרשמה לשרת</h2>
        <form class="register-form">
            <input type="text" placeholder="שם משתמש" required>
            <input type="email" placeholder="אימייל" required>
            <textarea placeholder="למה אתה רוצה להצטרף?" rows="4"></textarea>
            <button type="submit">שלח בקשה</button>
        </form>
    </div>
</section>
```

### 3. הוספת גלריית תמונות
```html
<!-- הוסף אחרי סעיף "על השרת" -->
<section class="gallery">
    <div class="container">
        <h2>גלריית תמונות</h2>
        <div class="gallery-grid">
            <div class="gallery-item">
                <img src="images/server1.jpg" alt="תמונה מהשרת">
            </div>
            <div class="gallery-item">
                <img src="images/server2.jpg" alt="תמונה מהשרת">
            </div>
            <div class="gallery-item">
                <img src="images/server3.jpg" alt="תמונה מהשרת">
            </div>
        </div>
    </div>
</section>
```

## 🔧 טיפים מתקדמים

### 1. הוספת אנימציות מותאמות אישית
```css
/* אנימציית רוטציה לאייקון */
@keyframes rotate {
    from { transform: rotate(0deg); }
    to { transform: rotate(360deg); }
}

.rotating-icon {
    animation: rotate 2s linear infinite;
}

/* אנימציית זוהר */
@keyframes glow {
    0%, 100% { box-shadow: 0 0 5px var(--primary-color); }
    50% { box-shadow: 0 0 20px var(--primary-color), 0 0 30px var(--primary-color); }
}

.glow-effect {
    animation: glow 2s ease-in-out infinite alternate;
}
```

### 2. הוספת אפקטים מיוחדים
```css
/* אפקט זכוכית */
.glass-effect {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.2);
}

/* אפקט גרדיאנט מתחלף */
.gradient-shift {
    background: linear-gradient(-45deg, #667eea, #764ba2, #ff6b6b, #28a745);
    background-size: 400% 400%;
    animation: gradientShift 3s ease infinite;
}

@keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}
```

### 3. הוספת אינטראקטיביות
```javascript
// הוספת אפקט hover מתקדם
document.querySelectorAll('.team-member').forEach(member => {
    member.addEventListener('mouseenter', function() {
        this.style.transform = 'translateY(-10px) scale(1.05)';
        this.style.boxShadow = '0 20px 40px rgba(0,0,0,0.2)';
    });
    
    member.addEventListener('mouseleave', function() {
        this.style.transform = 'translateY(0) scale(1)';
        this.style.boxShadow = '0 5px 20px rgba(0,0,0,0.1)';
    });
});
```

## 📊 מעקב וניתוח

### 1. הוספת Google Analytics
```html
<!-- הוסף ב-head של index.html -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

### 2. הוספת Facebook Pixel
```html
<!-- הוסף ב-head של index.html -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

---

**טיפים נוספים:**
- שמור על עקביות בעיצוב
- השתמש בתמונות באיכות גבוהה
- בדוק את האתר בדפדפנים שונים
- עדכן את התוכן באופן קבוע
- בקש משוב מהקהילה

**בהצלחה בהתאמה האישית! 🎉** 