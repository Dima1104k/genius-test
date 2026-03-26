# Конспект проєкту: Сучасна Пекарня

## Структура проєкту

```
genius-test/
├── index.html          # Головна сторінка
├── css/
│   └── main.min.css    # Скомпільований CSS (з SCSS)
├── js/
│   ├── modal.js        # Логіка модального вікна
│   ├── mobile-menu.js  # Логіка мобільного меню
│   └── formats-slider.js # Слайдер Swiper
├── scss/
│   ├── main.scss       # Точка входу SCSS
│   ├── _base.scss      # Базові стилі
│   ├── utils/          # Змінні, шрифти, утиліти
│   ├── components/     # Компоненти (кнопки, картки, інпути)
│   └── layouts/        # Секції (header, footer, sections)
├── images/             # Зображення та SVG-спрайт
└── fonts/              # Шрифти
```

---

## HTML-структура сторінки

```
<header>          — навігація + кнопка "Замовити дзвінок" + бургер
<main>
  <section.hero>           — заголовок та CTA-кнопка
  <section.advantages>     — список переваг
  <section.traditions>     — текст + фото пекаря
  <section.chefs>          — картки шеф-кухарів
  <section.formats>        — слайдер форматів (Swiper)
  <section.contact>        — форма + Google Maps iframe
</main>
<footer>          — логотип, меню, адреса, соцмережі
<div.backdrop>    — модальне вікно (прихований за замовчуванням)
```

---

## CSS-змінні (`:root`)

| Змінна | Значення | Використання |
|---|---|---|
| `--color-primary-dark` | `#31261a` | Основний текст |
| `--color-primary-light` | `#faf4ea` | Фон сторінки |
| `--color-brand-normal` | `#819b57` | Акцентний зелений |
| `--color-brand-dark` | `#465929` | Темно-зелений |
| `--color-secondary-dark` | `#a18268` | Коричневий |
| `--color-brand-light` | `#cfcfbc` | Світлий акцент |

---

## SCSS-брейкпоінти

```scss
$bp-mobile:  480px;
$bp-tablet:  768px;
$bp-desktop: 1280px;
```

Використання:
```scss
@media screen and (min-width: $bp-tablet) { ... }
```

---

## Базові стилі (`_base.scss`)

- `box-sizing: border-box` — для всіх елементів
- `body` — шрифт Poppins, розмір 16px (моб) / 18px (планшет+)
- `img` — `display: block`, `max-width: 100%`, `object-fit: cover`
- `ul` — `list-style: none`, `padding: 0`, `margin: 0`
- `address` — `font-style: normal`
- `h1-h6, p` — `margin-top: 0`

---

## Утилітарні класи

```css
.visually-hidden   /* Приховує елемент візуально (доступність) */
.text-brand        /* color: --color-brand-normal */
.text-brand-dark   /* color: --color-brand-dark */
.text-bold         /* font-weight: 600 */
.text-uppercase    /* text-transform: uppercase */
```

---

## JavaScript: Модальне вікно (`modal.js`)

```js
const modal = document.querySelector('.backdrop');
const modalBtnOpen = document.querySelector('.modal-btn-open');
const modalBtnClose = document.querySelector('.modal-btn-close');

const toggleModal = () => modal.classList.toggle('is-hidden');

modalBtnOpen.addEventListener('click', toggleModal);
modalBtnClose.addEventListener('click', toggleModal);
```

**Принцип:** клас `is-hidden` контролює видимість бекдропу.

---

## JavaScript: Мобільне меню (`mobile-menu.js`)

```js
const mobilemenu = document.querySelector('.mobile-menu');
const mobileBtnOpen = document.querySelector('.menu-btn-open');
const mobileBtnClose = document.querySelector('.menu-btn-close');

const toggleMenu = () => mobilemenu.classList.toggle('is-open');

mobileBtnOpen.addEventListener('click', toggleMenu);
mobileBtnClose.addEventListener('click', toggleMenu);
```

**Принцип:** клас `is-open` показує/приховує мобільне меню.

---

## JavaScript: Слайдер Swiper (`formats-slider.js`)

```js
const swiper = new Swiper('.swiper-container', {
  loop: true,
  slidesPerView: 1,
  spaceBetween: 20,
  breakpoints: {
    768:  { slidesPerView: 2 },
    1280: { slidesPerView: 3 },
  },
  pagination: {
    el: '.pagination',
    bulletClass: 'pagination__button',
    bulletActiveClass: 'pagination__button--active',
  },
  navigation: {
    nextEl: '.carousel-button.next',
    prevEl: '.carousel-button.prev',
  },
});
```

**Брейкпоінти слайдера:**
- Mobile: 1 слайд
- Tablet (768px+): 2 слайди
- Desktop (1280px+): 3 слайди

---

## Форма (HTML5 валідація)

```html
<form name="modal-form" autocomplete="off">
  <input type="text"  name="user-name"  placeholder="Ім'я"  required />
  <input type="tel"   name="user-tel"   placeholder="Телефон"
         pattern="^\+[0-9]{12}" required />
  <input type="email" name="user-email" placeholder="Електронна пошта" required />
  <button type="submit">Замовити дзвінок</button>
</form>
```

- `novalidate` на контактній формі — валідація вимкнена (лише стилізація)
- `pattern="^\+[0-9]{12}"` — телефон у форматі `+380XXXXXXXXX`

---

## SVG-спрайт

Іконки підключаються через `<use>`:

```html
<svg width="24" height="24">
  <use href="./images/icons.svg#icon-menu-2"></use>
</svg>
```

Доступні іконки: `#icon-menu-2`, `#icon-arrow`, `#icon-facebook`, `#icon-instagram`

---

## Адаптивні зображення (Retina)

```html
<img
  srcset="./images/baker-man.jpg 1x, ./images/baker-man@2x.jpg 2x"
  src="./images/baker-man.jpg"
  alt="..."
/>
```

- `1x` — для звичайних екранів
- `2x` — для Retina/HiDPI

---

## Структура SCSS (архітектура)

```
main.scss
 ├── utils/_fonts.scss      — @font-face підключення
 ├── utils/_variables.scss  — CSS-змінні + SCSS-змінні ($bp-*)
 ├── _base.scss             — reset + базові теги
 ├── utils/_texts.scss      — утилітарні текстові класи
 ├── utils/_utils.scss      — .visually-hidden
 ├── components/            — перевикористовувані компоненти
 │    ├── _buttons.scss
 │    ├── _carousel-button.scss
 │    ├── _chef-card.scss
 │    ├── _format-card.scss
 │    ├── _input.scss
 │    ├── _links.scss
 │    └── _pagination.scss
 └── layouts/               — секції сторінки
      ├── _header.scss
      ├── _hero-section.scss
      ├── _advantages-section.scss
      ├── _traditions-section.scss
      ├── _chefs-section.scss
      ├── _formats-section.scss
      ├── _contact-section.scss
      ├── _footer.scss
      ├── _mobile-menu.scss
      ├── _modal.scss
      ├── _section.scss
      ├── _container.scss
      └── _form-terms.scss
```

---

## Зовнішні бібліотеки

| Бібліотека | CDN | Використання |
|---|---|---|
| Swiper 12 | `cdn.jsdelivr.net/npm/swiper@12` | Слайдер форматів |

```html
<!-- CSS -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.css" />
<!-- JS -->
<script src="https://cdn.jsdelivr.net/npm/swiper@12/swiper-bundle.min.js"></script>
```

---

## Ключові HTML-класи та їх призначення

| Клас | Призначення |
|---|---|
| `.backdrop` | Обгортка модального вікна |
| `.is-hidden` | Приховує елемент (modal) |
| `.is-open` | Показує мобільне меню |
| `.modal-btn-open` | Будь-яка кнопка відкриття модалки |
| `.modal-btn-close` | Кнопка закриття модалки |
| `.menu-btn-open` | Кнопка-бургер |
| `.menu-btn-close` | Закриття мобільного меню |
| `.container` | Центрований контейнер з max-width |
| `.section` | Базові відступи для секцій |
| `.button` | Стилізована CTA-кнопка |
| `.link` | Стилізоване посилання навігації |
| `.swiper-container` | Контейнер слайдера |
| `.swiper-wrapper` | Обгортка слайдів |
| `.swiper-slide` | Окремий слайд |
