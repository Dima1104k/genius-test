# Теорія для верстки сайтів

---

## 1. HTML — Семантика

Семантичні теги описують **зміст**, а не зовнішній вигляд.

```html
<header>   — шапка сайту/секції
<nav>      — навігація
<main>     — головний контент (один на сторінку)
<section>  — тематична секція (має мати заголовок)
<article>  — самостійний блок (картка, стаття)
<footer>   — підвал
<address>  — контактна інформація
<aside>    — бокова панель
```

**Заголовки — ієрархія:**
```html
<h1> — один на сторінку, головний заголовок
<h2> — заголовки секцій
<h3> — заголовки підсекцій/карток
```

**Кнопки vs посилання:**
- `<button>` — дія (відкрити модалку, відправити форму)
- `<a href>` — перехід на іншу сторінку/якір

---

## 2. BEM — методологія іменування класів

**Block__Element--Modifier**

```
.header               ← блок
.header__nav          ← елемент блоку
.header__button       ← елемент блоку
.button--primary      ← модифікатор
.section__title--centered ← модифікатор елементу
```

**Правила:**
- Клас блоку не залежить від місця на сторінці
- Елемент завжди належить блоку (`.block__element`)
- Модифікатор змінює вигляд/стан (`.block--active`)

---

## 3. CSS — Основи

### Box Model
```css
box-sizing: border-box; /* width включає padding і border */
```

### Flexbox
```css
.container {
  display: flex;
  justify-content: space-between; /* по горизонталі */
  align-items: center;            /* по вертикалі */
  gap: 20px;                      /* відстань між елементами */
  flex-wrap: wrap;                /* перенос на новий рядок */
}
.item {
  flex: 1;        /* займає доступний простір */
  flex-shrink: 0; /* не стискається */
}
```

### Grid
```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 рівні колонки */
  gap: 24px;
}
/* Адаптив: */
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
```

### Position
```css
position: relative; /* точка відліку для absolute-дітей */
position: absolute; /* відносно nearest relative-батька */
position: fixed;    /* відносно вікна браузера */
position: sticky;   /* фіксується при скролі */
```

### Псевдоелементи
```css
.element::before { content: ''; display: block; }
.element::after  { content: ''; display: block; }
/* Використовуються для декоративних елементів */
```

---

## 4. CSS-змінні

```css
:root {
  --color-primary: #31261a;
  --color-accent: #819b57;
  --font-size-base: 16px;
}

.button {
  background-color: var(--color-accent);
  color: var(--color-primary);
}
```

**Навіщо:** міняєш одне значення — змінюється скрізь.

---

## 5. SCSS — розширення CSS

### Вкладеність
```scss
.header {
  background: #fff;

  &__nav {          /* → .header__nav */
    display: flex;
  }

  &__button {       /* → .header__button */
    color: red;
  }

  &:hover {         /* → .header:hover */
    opacity: 0.9;
  }
}
```

### Змінні
```scss
$bp-tablet: 768px;
$bp-desktop: 1280px;
```

### Медіазапити в SCSS
```scss
.card {
  font-size: 14px;

  @media screen and (min-width: $bp-tablet) {
    font-size: 18px;
  }
}
```

### Імпорт файлів
```scss
// main.scss — точка входу
@import './utils/variables';
@import './base';
@import './components/buttons';
@import './layouts/header';
```

### Архітектура папок
```
scss/
├── main.scss          ← тільки @import
├── _base.scss         ← reset + базові теги
├── utils/
│   ├── _variables.scss  ← змінні
│   ├── _fonts.scss      ← @font-face
│   └── _utils.scss      ← утиліти (.visually-hidden)
├── components/        ← кнопки, картки, інпути
└── layouts/           ← секції сторінки
```

---

## 6. Адаптивний дизайн (Responsive)

### Viewport meta (обов'язково!)
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
```

### Mobile-first підхід
```css
/* Спочатку стилі для мобільного */
.card { font-size: 14px; }

/* Потім розширюємо для більших екранів */
@media screen and (min-width: 768px)  { .card { font-size: 16px; } }
@media screen and (min-width: 1280px) { .card { font-size: 18px; } }
```

### Retina зображення
```html
<img
  srcset="image.jpg 1x, image@2x.jpg 2x"
  src="image.jpg"
  alt="..."
/>
```

---

## 7. Доступність (Accessibility)

### Приховати візуально але залишити для скрін-рідерів
```css
.visually-hidden {
  position: absolute;
  left: -10000px;
  width: 1px;
  height: 1px;
  overflow: hidden;
}
```

Використовується для `<label>`, прихованих `<h2>` у секціях без видимого заголовка.

### Alt у зображень
```html
<img src="logo.svg" alt="Логотип компанії" />  ← описує зміст
<img src="decor.svg" alt="" />                  ← декоративне, alt порожній
```

---

## 8. SVG-спрайт

**Один файл `icons.svg` містить всі іконки.**

Підключення іконки:
```html
<svg width="24" height="24">
  <use href="./images/icons.svg#icon-menu"></use>
</svg>
```

Стилізація через CSS:
```css
svg { fill: currentColor; } /* колір береться з color батька */
```

---

## 9. JavaScript — DOM

### Вибір елементів
```js
document.querySelector('.class')      // перший елемент
document.querySelectorAll('.class')   // всі елементи (NodeList)
document.getElementById('id')         // за id
```

### Класи
```js
element.classList.add('active')       // додати клас
element.classList.remove('active')    // видалити клас
element.classList.toggle('active')    // додати/видалити
element.classList.contains('active')  // перевірити наявність
```

### Події
```js
element.addEventListener('click', function() {
  // що робити при кліку
});

// Або стрілочна функція:
element.addEventListener('click', () => { ... });
```

### Патерн: Toggle через клас
```js
// Показати/приховати елемент
const modal = document.querySelector('.modal');
const btn = document.querySelector('.btn-open');

btn.addEventListener('click', () => {
  modal.classList.toggle('is-hidden');
});
```

```css
.modal { display: block; }
.modal.is-hidden { display: none; }
```

---

## 10. Форми

```html
<form name="contact-form" autocomplete="off" novalidate>
  <input type="text"  name="name"  placeholder="Ім'я"  required />
  <input type="tel"   name="phone" placeholder="Телефон"
         pattern="^\+[0-9]{12}" required />
  <input type="email" name="email" placeholder="Email" required />
  <button type="submit">Відправити</button>
</form>
```

**Атрибути:**
- `required` — обов'язкове поле
- `pattern` — регулярний вираз для валідації
- `novalidate` — вимикає браузерну валідацію (щоб стилізувати самому)
- `autocomplete="off"` — вимикає автозаповнення

---

## 11. Swiper.js — Слайдер

### Підключення (CDN)
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.css" />
<script src="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.js"></script>
```

### HTML-структура
```html
<div class="swiper-container">
  <ul class="swiper-wrapper">
    <li class="swiper-slide">Слайд 1</li>
    <li class="swiper-slide">Слайд 2</li>
    <li class="swiper-slide">Слайд 3</li>
  </ul>
</div>
<button class="prev">←</button>
<button class="next">→</button>
<div class="pagination"></div>
```

### Ініціалізація
```js
const swiper = new Swiper('.swiper-container', {
  loop: true,           // нескінченний цикл
  slidesPerView: 1,     // кількість слайдів
  spaceBetween: 20,     // відстань між слайдами

  breakpoints: {        // адаптив
    768:  { slidesPerView: 2 },
    1280: { slidesPerView: 3 },
  },

  navigation: {
    prevEl: '.prev',
    nextEl: '.next',
  },

  pagination: {
    el: '.pagination',
    clickable: true,
  },
});
```

---

## 12. Модальне вікно — Патерн

### HTML
```html
<!-- Кнопка відкриття — скрізь де потрібно -->
<button class="modal-btn-open">Відкрити</button>

<!-- Модалка — в кінці body -->
<div class="backdrop is-hidden">
  <div class="modal">
    <button class="modal-btn-close">✕</button>
    <!-- контент модалки -->
  </div>
</div>
```

### CSS
```css
.backdrop {
  position: fixed;
  inset: 0;                    /* top:0 right:0 bottom:0 left:0 */
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
}
.backdrop.is-hidden { display: none; }

.modal {
  position: relative;
  background: #fff;
  padding: 40px;
  border-radius: 8px;
  max-width: 500px;
  width: 100%;
}
```

### JS
```js
const backdrop = document.querySelector('.backdrop');
const toggle = () => backdrop.classList.toggle('is-hidden');

document.querySelector('.modal-btn-open').addEventListener('click', toggle);
document.querySelector('.modal-btn-close').addEventListener('click', toggle);
```

---

## 13. Мобільне меню — Патерн

### HTML
```html
<button class="menu-btn-open">☰</button>

<div class="mobile-menu">
  <button class="menu-btn-close">✕</button>
  <nav>...</nav>
</div>
```

### CSS
```css
.mobile-menu {
  position: fixed;
  top: 0; right: 0;
  width: 280px;
  height: 100%;
  background: #fff;
  transform: translateX(100%);  /* приховано за екраном */
  transition: transform 0.3s;
}
.mobile-menu.is-open {
  transform: translateX(0);     /* показати */
}
```

### JS
```js
const menu = document.querySelector('.mobile-menu');
const toggle = () => menu.classList.toggle('is-open');

document.querySelector('.menu-btn-open').addEventListener('click', toggle);
document.querySelector('.menu-btn-close').addEventListener('click', toggle);
```

---

## 14. Google Maps — вставка iframe

```html
<iframe
  src="https://www.google.com/maps/embed?pb=..."
  width="600"
  height="450"
  allowfullscreen=""
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade"
></iframe>
```

Посилання беремо з Google Maps → Поділитися → Вставити карту.

---

## 15. Шрифти — Google Fonts / локальні

### Google Fonts (у `<head>`)
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
```

### Локальні шрифти (SCSS)
```scss
@font-face {
  font-family: 'Poppins';
  src: url('../fonts/poppins-300.woff2') format('woff2');
  font-weight: 300;
  font-style: normal;
  font-display: swap;  /* не блокує рендер */
}
```

Підключення в CSS:
```css
body { font-family: 'Poppins', sans-serif; }
```

---

## 16. Загальний чеклист перед здачею проєкту

- [ ] `<meta viewport>` є в `<head>`
- [ ] Всі зображення мають `alt`
- [ ] Є `<h1>` (один на сторінку)
- [ ] `box-sizing: border-box` задано глобально
- [ ] Сайт виглядає нормально на 375px, 768px, 1280px
- [ ] Кнопки — `<button>`, посилання — `<a>`
- [ ] Форма має `label` для кожного `input`
- [ ] `display: block` для `<img>`
- [ ] Немає горизонтального скролу
- [ ] Favicon підключено
