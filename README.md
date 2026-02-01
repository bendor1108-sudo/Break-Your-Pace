<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Break Your Pace</title>
  <meta name="description" content="Break Your Pace – פלטפורמת ריצה דיגיטלית לשיפור קצב, מנטליות ותוצאות בכל מרחק." />

  <style>
    :root {
      --red: #e10600;
      --dark: #0b0b0b;
      --gray: #1a1a1a;
      --text: #f5f5f5;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Segoe UI', system-ui, sans-serif;
      background: var(--dark);
      color: var(--text);
      line-height: 1.6;
    }

    /* HERO */
    .hero {
      min-height: 100vh;
      background:
        linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.85)),
        url('https://upload.wikimedia.org/wikipedia/commons/6/6d/Eliud_Kipchoge_Berlin_2015.jpg') center/cover no-repeat;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 40px 20px;
    }

    .hero h1 {
      font-size: clamp(48px, 8vw, 92px);
      margin: 0 0 20px;
      letter-spacing: 3px;
      direction: ltr;
    }

    .hero p {
      max-width: 900px;
      font-size: 22px;
      margin: 0 auto 40px;
    }

    .btn {
      display: inline-block;
      padding: 16px 42px;
      background: var(--red);
      color: #fff;
      border-radius: 50px;
      text-decoration: none;
      font-weight: bold;
      font-size: 18px;
      transition: transform .2s, box-shadow .2s;
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 30px rgba(225,6,0,.5);
    }

    section {
      padding: 100px 20px;
    }

    h2 {
      text-align: center;
      font-size: 44px;
      margin-bottom: 60px;
    }

    .container {
      max-width: 1200px;
      margin: auto;
    }

    /* WHY */
    .why {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px,1fr));
      gap: 30px;
    }

    .why-box {
      background: var(--gray);
      padding: 40px;
      border-radius: 20px;
      border-right: 6px solid var(--red);
    }

    /* LEVELS */
    .levels {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px,1fr));
      gap: 40px;
    }

    .level {
      background: linear-gradient(160deg, #111, #000);
      padding: 45px;
      border-radius: 28px;
      box-shadow: 0 15px 40px rgba(0,0,0,.6);
    }

    .level h3 {
      font-size: 32px;
      margin-top: 0;
      color: var(--red);
    }

    /* DISTANCES */
    .distances {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px,1fr));
      gap: 25px;
    }

    .distance {
      background: #111;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      font-size: 22px;
      border: 1px solid #222;
    }

    /* CTA */
    .cta-section {
      background: radial-gradient(circle at top, #2a0000, #000);
      text-align: center;
    }

    footer {
      background: #000;
      text-align: center;
      padding: 50px 20px;
      font-size: 14px;
      color: #aaa;
    }

    footer a {
      color: var(--red);
      text-decoration: none;
      margin: 0 10px;
    }
  </style>
</head>
<body>

<!-- HERO -->
<section class="hero">
  <div>
    <h1>Break Your Pace</h1>
    <p>
      זו לא עוד תוכנית ריצה. זו מערכת דיגיטלית שבנויה לפרוץ קצבים,
      לחזק מנטליות ולהפוך אותך לרץ טוב יותר – בכל מרחק, בכל רמה.
    </p>
    <a href="#levels" class="btn">התחל לשבור גבולות</a>
  </div>
</section>

<!-- WHY -->
<section>
  <h2>למה Break Your Pace?</h2>
  <div class="container why">
    <div class="why-box">📹 ספריית וידאו מקצועית – טכניקה, אימונים וניתוח ריצה</div>
    <div class="why-box">🧠 אימון מנטלי – משמעת, פוקוס ועבודה תחת עייפות</div>
    <div class="why-box">📈 שיטות מוכחות – לא ניחושים, לא ריצות סתמיות</div>
    <div class="why-box">🔥 מוטיבציה יומיומית – כי פריצה אמיתית מתחילה בראש</div>
  </div>
</section>

<!-- LEVELS -->
<section id="levels">
  <h2>בחר את הרמה שלך</h2>
  <div class="container levels">
    <div class="level">
      <h3>מתחילים</h3>
      <p>לבניית בסיס חזק, טכניקה נכונה והרגלי ריצה.</p>
      <ul>
        <li>יסודות ריצה</li>
        <li>מניעת פציעות</li>
        <li>בניית התמדה</li>
      </ul>
    </div>
    <div class="level">
      <h3>ביניים</h3>
      <p>לשיפור קצבים, נפחים ושליטה בגוף.</p>
      <ul>
        <li>אינטרוולים וטמפו</li>
        <li>ניהול עומס</li>
        <li>חיזוק מנטלי</li>
      </ul>
    </div>
    <div class="level">
      <h3>מתקדמים</h3>
      <p>למי שמכוון לשיאים אישיים ומרוצים.</p>
      <ul>
        <li>אסטרטגיות תחרות</li>
        <li>ניהול נפחים גבוהים</li>
        <li>מיינדסט של אלופים</li>
      </ul>
    </div>
  </div>
</section>

<!-- DISTANCES -->
<section>
  <h2>מרחקי אימון</h2>
  <div class="container distances">
    <div class="distance">2000 מ'</div>
    <div class="distance">3000 מ'</div>
    <div class="distance">5000 מ'</div>
    <div class="distance">10,000 מ'</div>
    <div class="distance">חצי מרתון – 21.1 ק"מ</div>
    <div class="distance">מרתון – 42.2 ק"מ</div>
  </div>
</section>

<!-- CTA -->
<section class="cta-section">
  <h2>אין גבול ליכולת האנושית</h2>
  <p>הצטרף לפלטפורמה שמאמנת גם את הרגליים – וגם את הראש.</p>
  <a href="#" class="btn">הצטרפות לפלטפורמה</a>
</section>

<footer>
  <p>© Break Your Pace</p>
  <div>
    <a href="#">אודות</a>
    <a href="#">תוכניות</a>
    <a href="#">בלוג</a>
    <a href="#">צור קשר</a>
  </div>
</footer>

</body>
</html>
