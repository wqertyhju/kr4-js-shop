# kr4-js-shop — интерактивный интернет-магазин на JavaScript

## Контрольная работа №4

Тема: «JavaScript: интерактивность, DOM, события, формы и валидация».

Проект создан на основе контрольной работы №3 (kr3-responsive-shop) — адаптивной версии интернет-магазина на HTML/CSS.

## Ссылка на опубликованную версию

GitHub Pages: https://wqertyhju.github.io/kr4-js-shop/

Репозиторий: https://github.com/wqertyhju/kr4-js-shop

## Структура проекта

kr4-js-shop/
├── index.html
├── catalog.html
├── product.html
├── cart.html
├── order.html
├── contacts.html
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   ├── data.js
│   ├── main.js
│   ├── catalog.js
│   ├── cart.js
│   └── validation.js
├── images/
├── README.md
└── .gitignore

## JavaScript-файлы

- data.js — массив товаров products (10 товаров) и объект product для практики №15.
- main.js — общие функции: formatPrice, getDiscountValue, getFinalPrice, getAvailabilityStatus, getShortDescription, searchProducts, filterProductsByCategory, filterAvailableProducts, sortProductsByPrice, countProducts, countAvailableProducts, calculateAveragePrice, calculateTotalPrice. Также логика модального окна заявки.
- catalog.js — вывод карточек товаров через document.createElement, поиск, фильтрация, сортировка, делегирование клика по кнопкам «В корзину».
- cart.js — корзина: добавление, удаление, расчёт суммы через reduce, сохранение в localStorage, счётчик в шапке.
- validation.js — базовая валидация формы заявки: имя, e-mail, телефон, тема, согласие; вывод ошибок на страницу.

## Массив товаров

В js/data.js массив products содержит 10 товаров. У каждого товара одинаковая структура:

- id — уникальный числовой идентификатор;
- title — название;
- category — категория (kitchen, home, electronics, books, light);
- price — цена числом;
- discountPercent — скидка в процентах;
- rating — рейтинг;
- isAvailable — наличие (true/false).

## Реализованные функции

- поиск по названию (searchProducts) — trim, toLowerCase, includes;
- фильтрация по категории (filterProductsByCategory) — filter;
- фильтрация по наличию (filterAvailableProducts) — filter;
- сортировка по цене (sortProductsByPrice) — sort на копии массива;
- количество товаров (countProducts);
- количество в наличии (countAvailableProducts);
- средняя цена (calculateAveragePrice) — reduce;
- общая стоимость (calculateTotalPrice) — reduce;
- форматирование цены (formatPrice).

## Поиск, фильтрация, сортировка

На странице catalog.html есть панель управления:

- поле поиска [data-catalog-search] — фильтрует по вхождению подстроки в название;
- select категории [data-catalog-category] — значения all, kitchen, home, electronics, books, light;
- select сортировки [data-catalog-sort] — default, price-asc, price-desc;
- контейнер [data-products-container] — карточки генерируются через JavaScript;
- блок сообщения [data-catalog-message] — количество найденных товаров или пустое состояние.

## Валидация формы

На странице order.html форма #order-form проверяет:

- имя — минимум 2 символа;
- e-mail — регулярное выражение;
- телефон — 10–18 цифр и допустимые символы (необязательное поле);
- тема заявки — обязательный выбор;
- согласие на обработку данных — обязательная галочка.

Ошибки выводятся в блок [data-form-error] через textContent, проблемные поля получают aria-invalid="true". После корректного заполнения показывается #success-message и форма очищается. alert() не используется.

## Безопасный вывод данных

Пользовательские данные и данные из массива товаров вставляются только через textContent и document.createElement. innerHTML для пользовательских данных не используется — это защищает от XSS.

## Самостоятельные доработки

- Реализована корзина с добавлением и удалением товаров (js/cart.js).
- Расчёт суммы корзины через reduce (calculateCartTotal).
- Корзина сохраняется в localStorage (ключ kr4-cart).
- Счётчик товаров в корзине в шапке всех страниц ([data-cart-count]).
- Пустое состояние каталога: сообщение «Товары не найдены. Измените поиск или фильтр.».
- Пустое состояние корзины: сообщение «Корзина пуста.».
- Код структурирован по файлам: data.js, main.js, catalog.js, cart.js, validation.js.

## Как запустить

1. Склонировать репозиторий: git clone https://github.com/wqertyhju/kr4-js-shop.git
2. Открыть index.html в браузере или запустить через Live Server.
3. Открыть DevTools → Console для проверки вывода функций.

## Как проверить

- catalog.html: 10 карточек, поиск «чайник» → 1, «абракадабра» → пустое состояние, категория «Книги» → 2, сортировка по цене, клик «В корзину».
- cart.html: товары из localStorage, счётчик, удаление, сумма.
- order.html: пустая форма → ошибки на странице, корректная → «Форма успешно отправлена!».
- DevTools → Console: критических ошибок нет.

## Автор

ФИО: Петренко Владимир Николаевич
Группа: ЭФБО-17-25
