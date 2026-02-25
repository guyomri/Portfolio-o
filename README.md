<!doctype html>
<html lang="he" dir="rtl">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>פרויקט — שם מלא</title>
  <link rel="stylesheet" href="assets/css/styles.css" />
</head>
<body>
  <header class="header">
    <div class="container header__inner">
      <a class="brand" href="index.html">
        <span class="brand__name">שם מלא</span>
        <span class="brand__tag">תיק עבודות</span>
      </a>
      <nav class="nav" aria-label="ניווט">
        <a class="nav__link" href="index.html#work">חזרה לעבודות</a>
        <a class="nav__link" href="about.html">אודות</a>
      </nav>
    </div>
  </header>

  <main class="section">
    <div class="container">
      <div id="projectHeader" class="section__head"></div>

      <div class="project">
        <div class="project__gallery" id="projectGallery"></div>

        <aside class="project__meta card" id="projectMeta"></aside>
      </div>
    </div>
  </main>

  <footer class="footer">
    <div class="container footer__inner">
      <p>© <span id="year"></span> שם מלא.</p>
      <a href="index.html#work">עוד עבודות</a>
    </div>
  </footer>

  <script src="assets/js/app.js" defer></script>
</body>
</html>
