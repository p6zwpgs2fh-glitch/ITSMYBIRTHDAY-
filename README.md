# ITSMYBIRTHDAY-
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#f5efe5">
  <title>Анжелика — 25 лет | Приглашение</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Manrope:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>
    :root {
      --cream: #f5efe5;
      --beige: #e8dccb;
      --terracotta: #ad634c;
      --olive: #777d57;
      --green: #384b3b;
      --dark: #292b24;
      --muted: #777467;
      --white: #fffaf2;
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      background: var(--cream);
      color: var(--dark);
      font-family: 'Manrope', sans-serif;
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1120px, 88%);
      margin: auto;
    }

    .serif {
      font-family: 'Cormorant Garamond', serif;
    }

    .eyebrow {
      font-size: 10px;
      letter-spacing: 4px;
      text-transform: uppercase;
      color: var(--olive);
      font-weight: 600;
    }

    /* HERO */

    .hero {
      min-height: 100svh;
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
      text-align: center;
      padding: 90px 20px;
      overflow: hidden;
    }

    .hero::before,
    .hero::after {
      content: '';
      position: absolute;
      border: 1px solid rgba(119,125,87,.25);
      border-radius: 50%;
      pointer-events: none;
    }

    .hero::before {
      width: 580px;
      height: 580px;
      top: -280px;
      left: -250px;
    }

    .hero::after {
      width: 650px;
      height: 650px;
      bottom: -390px;
      right: -270px;
    }

    .hero-content {
      position: relative;
      z-index: 1;
      max-width: 800px;
      animation: heroIn 1.4s ease both;
    }

    .hero-label {
      display: inline-block;
      padding: 11px 22px;
      border: 1px solid rgba(119,125,87,.4);
      border-radius: 50px;
      color: var(--olive);
      font-size: 10px;
      letter-spacing: 3px;
      text-transform: uppercase;
      margin-bottom: 35px;
    }

    .hero h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(75px, 13vw, 155px);
      font-weight: 400;
      line-height: .85;
      color: var(--terracotta);
    }

    .hero-age {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(45px, 7vw, 76px);
      color: var(--olive);
      margin-top: 20px;
      font-weight: 400;
    }

    .hero-description {
      font-size: 13px;
      line-height: 2;
      color: var(--muted);
      margin: 30px auto 35px;
      max-width: 390px;
    }

    .main-button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 16px 35px;
      border-radius: 50px;
      background: var(--green);
      color: var(--white);
      font-size: 11px;
      letter-spacing: 2px;
      text-transform: uppercase;
      transition: .3s;
    }

    .main-button:hover {
      background: var(--terracotta);
      transform: translateY(-4px);
    }

    .scroll-hint {
      position: absolute;
      bottom: 30px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 9px;
      letter-spacing: 3px;
      color: var(--muted);
      text-transform: uppercase;
    }

    /* SECTIONS */

    section {
      padding: 110px 0;
    }

    .section-heading {
      text-align: center;
      margin-bottom: 55px;
    }

    .section-heading h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(44px, 7vw, 72px);
      font-weight: 400;
      margin-top: 12px;
      color: var(--green);
    }

    .section-heading p {
      font-size: 12px;
      color: var(--muted);
      margin-top: 12px;
      line-height: 1.8;
    }

    /* INVITATION */

    .invitation {
      background: var(--white);
      text-align: center;
    }

    .invitation-text {
      max-width: 660px;
      margin: auto;
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(25px, 4vw, 36px);
      line-height: 1.5;
      color: #555548;
    }

    .invitation-text span {
      color: var(--terracotta);
      font-style: italic;
    }

    .flower {
      font-size: 35px;
      color: var(--olive);
      margin-top: 30px;
    }

    /* DATE */

    .date-section {
      background: var(--green);
      color: var(--white);
      text-align: center;
    }

    .date-section .eyebrow {
      color: #c5b99d;
    }

    .date-section h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(65px, 11vw, 120px);
      font-weight: 400;
      margin: 20px 0 5px;
      line-height: 1;
    }

    .date-month {
      font-family: 'Cormorant Garamond', serif;
      font-size: 42px;
      color: #d3b39a;
    }

    .date-time {
      margin-top: 35px;
      font-size: 12px;
      letter-spacing: 3px;
      color: #e5dfd1;
      text-transform: uppercase;
    }

    .date-line {
      width: 55px;
      height: 1px;
      background: var(--terracotta);
      margin: 30px auto;
    }

    /* COUNTDOWN */

    .countdown {
      display: flex;
      justify-content: center;
      gap: clamp(15px, 5vw, 55px);
      margin-top: 50px;
    }

    .count-item {
      min-width: 55px;
    }

    .count-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(40px, 6vw, 60px);
      color: #fffaf2;
    }

    .count-label {
      font-size: 9px;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: #c5b99d;
      margin-top: 5px;
    }

    /* PLACE */

    .place-section {
      background: var(--beige);
    }

    .place-card {
      max-width: 760px;
      margin: auto;
      padding: 65px 25px;
      text-align: center;
      background: var(--cream);
      border: 1px solid rgba(119,125,87,.25);
      position: relative;
    }

    .place-card::before {
      content: '✳';
      position: absolute;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      color: var(--terracotta);
      font-size: 23px;
    }

    .place-name {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(40px, 7vw, 65px);
      font-weight: 500;
      color: var(--terracotta);
      margin-top: 10px;
    }

    .place-address {
      font-size: 13px;
      line-height: 2;
      color: var(--muted);
      margin: 15px 0 30px;
    }

    .map-button {
      display: inline-block;
      padding: 14px 28px;
      border: 1px solid var(--olive);
      color: var(--green);
      border-radius: 50px;
      font-size: 10px;
      letter-spacing: 2px;
      text-transform: uppercase;
      transition: .3s;
    }

    .map-button:hover {
      background: var(--olive);
      color: white;
    }

    /* EVENING */

    .evening {
      background: var(--white);
    }

    .evening-list {
      max-width: 650px;
      margin: auto;
    }

    .evening-item {
      display: flex;
      align-items: center;
      gap: 25px;
      padding: 23px 10px;
      border-bottom: 1px solid rgba(119,125,87,.2);
    }

    .evening-number {
      font-family: 'Cormorant Garamond', serif;
      font-size: 32px;
      color: var(--terracotta);
    }

    .evening-item p {
      font-size: 12px;
      color: var(--muted);
      line-height: 1.8;
    }

    /* FINAL */

    .final-section {
      background: var(--cream);
      text-align: center;
      padding: 130px 20px;
    }

    .final-section h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(55px, 10vw, 100px);
      font-weight: 400;
      color: var(--terracotta);
      line-height: 1;
      margin: 25px 0;
    }

    .final-section p {
      font-size: 13px;
      color: var(--muted);
      line-height: 2;
    }

    .signature {
      font-family: 'Cormorant Garamond', serif;
      font-size: 29px;
      font-style: italic;
      color: var(--olive);
      margin-top: 35px;
    }

    footer {
      background: var(--green);
      padding: 25px;
      text-align: center;
      color: #d5d0c3;
      font-size: 9px;
      letter-spacing: 3px;
      text-transform: uppercase;
    }

    /* ANIMATIONS */

    .reveal {
      opacity: 0;
      transform: translateY(35px);
      transition: opacity .9s ease, transform .9s ease;
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @keyframes heroIn {
      from {
        opacity: 0;
        transform: translateY(25px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @media(max-width: 600px) {
      section {
        padding: 85px 0;
      }

      .hero {
        min-height: 95svh;
      }

      .hero-label {
        font-size: 8px;
        letter-spacing: 2px;
      }

      .invitation-text {
        padding: 0 8px;
      }

      .place-card {
        padding: 65px 15px 45px;
      }

      .countdown {
        gap: 13px;
      }

      .count-number {
        font-size: 39px;
      }

      .count-label {
        font-size: 8px;
        letter-spacing: 1px;
      }
    }

    @media(prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation: none !important;
        transition: none !important;
      }

      .reveal {
        opacity: 1;
        transform: none;
      }
    }
  </style>
</head>

<body>

  <!-- HERO -->
  <header class="hero">
    <div class="hero-content">
      <div class="hero-label">Приглашение на особенный вечер</div>

      <h1>Анжелика</h1>

      <div class="hero-age">25 лет</div>

      <p class="hero-description">
        Один особенный день, близкие люди,
        тёплая атмосфера и множество счастливых моментов.
        Буду рада разделить этот праздник с тобой!
      </p>

      <a href="#invitation" class="main-button">
        Принять приглашение
      </a>
    </div>

    <div class="scroll-hint">Листайте вниз ↓</div>
  </header>

  <!-- INVITATION -->
  <section class="invitation" id="invitation">
    <div class="container reveal">
      <div class="section-heading">
        <div class="eyebrow">A special day</div>
        <h2>Дорогие друзья!</h2>
      </div>

      <p class="invitation-text">
        Время летит, и вот мне уже <span>25!</span>
        Хочу провести этот день в окружении
        дорогих мне людей, наполнить его
        улыбками, разговорами и прекрасными воспоминаниями.
        <br><br>
        Буду счастлива видеть тебя среди гостей!
      </p>

      <div class="flower">✳</div>
    </div>
  </section>

  <!-- DATE -->
  <section class="date-section">
    <div class="container reveal">
      <div class="eyebrow">Save the date</div>

      <h2>12</h2>
      <div class="date-month">декабря</div>

      <div class="date-line"></div>

      <div class="date-time">
        Сбор гостей · 14:00
      </div>

      <div class="countdown">
        <div class="count-item">
          <div class="count-number" id="days">00</div>
          <div class="count-label">Дней</div>
        </div>

        <div class="count-item">
          <div class="count-number" id="hours">00</div>
          <div class="count-label">Часов</div>
        </div>

        <div class="count-item">
          <div class="count-number" id="minutes">00</div>
          <div class="count-label">Минут</div>
        </div>

        <div class="count-item">
          <div class="count-number" id="seconds">00</div>
          <div class="count-label">Секунд</div>
        </div>
      </div>
    </div>
  </section>

  <!-- PLACE -->
  <section class="place-section">
    <div class="container reveal">
      <div class="section-heading">
        <div class="eyebrow">The location</div>
        <h2>Где встречаемся?</h2>
        <p>Место, где нас ждёт уютный и незабываемый вечер.</p>
      </div>

      <div class="place-card">
        <div class="place-name">Лесная Заимка</div>

        <div class="place-address">
          ул. Лесная, 7а<br>
          Геленджик
        </div>

        <a
          class="map-button"
          href="https://www.google.com/maps/search/?api=1&query=Лесная+Заимка+ул.+Лесная+7а+Геленджик"
          target="_blank"
          rel="noopener noreferrer"
        >
          Посмотреть на карте ↗
        </a>
      </div>
    </div>
  </section>

  <!-- EVENING -->
  <section class="evening">
    <div class="container reveal">
      <div class="section-heading">
        <div class="eyebrow">Our evening</div>
        <h2>Планы на вечер</h2>
        <p>Немного того, что сделает этот день особенным.</p>
      </div>

      <div class="evening-list">
        <div class="evening-item">
          <div class="evening-number">01</div>
          <p>Встречаемся, обнимаемся и наслаждаемся атмосферой.</p>
        </div>

        <div class="evening-item">
          <div class="evening-number">02</div>
          <p>Вкусная еда, душевные разговоры и праздничные тосты.</p>
        </div>

        <div class="evening-item">
          <div class="evening-number">03</div>
          <p>Музыка, улыбки, танцы и самые тёплые воспоминания.</p>
        </div>

        <div class="evening-item">
          <div class="evening-number">04</div>
          <p>Проводим этот день красиво и с любовью!</p>
        </div>
      </div>
    </div>
  </section>

  <!-- FINAL -->
  <section class="final-section">
    <div class="reveal">
      <div class="eyebrow">With love</div>

      <h2>До встречи!</h2>

      <p>
        Самое ценное в празднике — люди,
        с которыми мы его разделяем.
        <br>
        Очень жду нашей встречи!
      </p>

      <div class="signature">С любовью, Анжелика ♡</div>
    </div>
  </section>

  <footer>
    12 декабря · Анжелике 25
  </footer>

  <script>
    // Обратный отсчёт до 12 декабря, 14:00.
    // Если дата уже прошла, отсчёт переносится на следующий год.

    function getBirthdayDate() {
      const now = new Date();
      let year = now.getFullYear();

      let target = new Date(year, 11, 12, 14, 0, 0);

      if (target <= now) {
        target = new Date(year + 1, 11, 12, 14, 0, 0);
      }

      return target;
    }

    const birthday = getBirthdayDate();

    function updateCountdown() {
      const now = new Date();
      const difference = birthday - now;

      if (difference <= 0) return;

      const days = Math.floor(difference / 86400000);
      const hours = Math.floor((difference % 86400000) / 3600000);
      const minutes = Math.floor((difference % 3600000) / 60000);
      const seconds = Math.floor((difference % 60000) / 1000);

      document.getElementById('days').textContent =
        String(days).padStart(2, '0');

      document.getElementById('hours').textContent =
        String(hours).padStart(2, '0');

      document.getElementById('minutes').textContent =
        String(minutes).padStart(2, '0');

      document.getElementById('seconds').textContent =
        String(seconds).padStart(2, '0');
    }

    updateCountdown();
    setInterval(updateCountdown, 1000);

    // Плавное появление секций при прокрутке.

    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.classList.add('visible');
            observer.unobserve(entry.target);
          }
        });
      },
      {
        threshold: 0.12
      }
    );

    document.querySelectorAll('.reveal').forEach((element) => {
      observer.observe(element);
    });
  </script>

</body>
</html>
