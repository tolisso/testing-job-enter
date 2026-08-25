# Баг-репорт: Restful Booker

## BUG-1. Фильтры дат `GET /booking` не соответствуют спецификации

**Уровень:** Critical  
**API:** `GET /booking`  
**Связанные тесты:** `filtersByCheckinRelativeToBookingDate`, `filtersByCheckoutRelativeToBookingDate`, `filtersByAllParameters`

По спецификации оба фильтра — с этой даты включительно:

- `checkin` — вернуть брони, у которых дата заезда **больше или равна** дате в запросе (`booking.checkin >= filter`);
- `checkout` — вернуть брони, у которых дата выезда **больше или равна** дате в запросе (`booking.checkout >= filter`).

Фактически сравнение другое:

| Фильтр | Как должно быть | Как работает сейчас |
|---|---|---|
| `checkin` | `<=` (включительно: равенство тоже попадает в выборку) | `<` (строго меньше: бронь с той же датой заезда **не** находится) |
| `checkout` | `<=` (включительно: равенство и все более поздние даты) | `==` (только точное совпадение даты выезда) |

---

## BUG-2. `GET /booking` отвечает 500 вместо 400 на неверные даты

**Уровень:** Medium  
**API:** `GET /booking`  
**Связанные тесты:** `GetBookingIds additional`

Невалидная дата в query — ошибка клиента, ожидается **400**. API отвечает **500**.

| Запрос | Ожидание | Факт |
|---|---|---|
| `?checkin=2024-00-00` | 400 | 500 |
| `?checkout=2024-00-00` | 400 | 500 |

---

## BUG-3. `POST /booking` принимает невалидные данные или отвечает 500

**Уровень:** Critical  
**API:** `POST /booking`  
**Связанные тесты:** `rejectsNegativeTotalprice`, `CreateBooking additional`

Ожидается **400**. Фактически:

- `totalprice`, `depositpaid`, `additionalneeds` — другой тип сохраняется, **200**;
- `checkin`, `checkout` — невалидная дата сохраняется, **200**;
- иначе неправильный тип, `null` или отсутствие поля — **500**;
- отрицательный `totalprice` — **200**.

| Поле | Пример | Ожидание | Факт |
|---|---|---|---|
| `totalprice` | `"abc"` | 400 | 200, сохраняет |
| `totalprice` | `-100` | 400 | 200 |
| `depositpaid` | `"yes"` | 400 | 200, сохраняет |
| `additionalneeds` | `99` | 400 | 200, сохраняет |
| `checkin` | `"01-01-2018"` / `"not-a-date"` | 400 | 200, сохраняет |
| `checkout` | `"2019/01/01"` | 400 | 200, сохраняет |
| `firstname` / `lastname` | нет поля, `null`, число / boolean | 400 | 500 |
| `totalprice` | нет поля, `null` | 400 | 500 |
| `depositpaid` | нет поля, `null` | 400 | 500 |
| `bookingdates` | нет поля, `null`, строка | 400 | 500 |
| `checkin` / `checkout` | нет поля, `null` | 400 | 500 |

---

## BUG-4. `PUT /booking/:id` принимает невалидные данные или отвечает 500

**Уровень:** Critical  
**API:** `PUT /booking/:id`  
**Связанные тесты:** `rejectsNegativeTotalprice`, `UpdateBooking additional`

Ожидается **400**. Фактически:

- `totalprice`, `depositpaid`, `additionalneeds` — другой тип сохраняется, **200**;
- `checkin`, `checkout` — невалидная дата сохраняется, **200**;
- `firstname`, `lastname` — другой тип — **500**;
- отрицательный `totalprice` — **200**.

| Поле | Пример | Ожидание | Факт |
|---|---|---|---|
| `totalprice` | `"abc"` | 400 | 200, сохраняет |
| `depositpaid` | `"yes"` | 400 | 200, сохраняет |
| `additionalneeds` | `99` | 400 | 200, сохраняет |
| `checkin` | `"01-01-2018"` / `"not-a-date"` | 400 | 200, сохраняет |
| `checkout` | `"2019/01/01"` | 400 | 200, сохраняет |
| `firstname` | `123` | 400 | 500 |
| `lastname` | `true` | 400 | 500 |
| `totalprice` | `-100` | 400 | 200 |

---

## BUG-5. `PATCH /booking/:id` принимает любой тип и `null` в полях тела

**Уровень:** Critical  
**API:** `PATCH /booking/:id`  
**Связанные тесты:** `rejectsNegativeTotalprice`, `PartialUpdateBooking additional`

В body (`firstname`, `lastname`, `totalprice`, `depositpaid`, `additionalneeds`, `bookingdates` и вложенные даты) можно передать значение **любого типа** или `null`. API отвечает **200**. Ожидается **400**.

Отрицательный `totalprice` (например `-100`) тоже принимается с **200**, ошибки нет.

Примеры, которые сейчас проходят:

- `firstname`: `null` или `123`
- `lastname`: `null` или `true`
- `totalprice`: `null` или `"abc"`
- `depositpaid`: `null` или `"yes"`
- `additionalneeds`: `null` или `99`
- `bookingdates`: `null` или `"2018-01-01"`
- `checkin` / `checkout`: `"01-01-2018"`, `"2019/01/01"`

---

## BUG-6. Checkin позже checkout принимается на create / update / patch

**Уровень:** Critical  
**API:** `POST /booking`, `PUT /booking/:id`, `PATCH /booking/:id`  
**Связанные тесты:** `rejectsCheckoutBeforeCheckin` (POST, PUT, PATCH), `rejectsCheckoutBeforeExistingCheckin`, `rejectsCheckinAfterExistingCheckout`

Ожидается **400**: дата выезда не может быть раньше даты заезда. API отвечает **200** и сохраняет невозможный период.

| API | Сценарий | Пример | Ожидание | Факт |
|---|---|---|---|---|
| `POST /booking` | обе даты сразу | checkin `2025-12-01`, checkout `2025-11-15` | 400 | 200 |
| `PUT /booking/:id` | обе даты сразу | checkin `2025-12-01`, checkout `2025-11-15` | 400 | 200 |
| `PATCH /booking/:id` | только checkout раньше текущего checkin | checkout `2017-12-01` при checkin `2018-01-01` | 400 | 200 |
| `PATCH /booking/:id` | только checkin позже текущего checkout | checkin `2019-06-01` при checkout `2019-01-01` | 400 | 200 |
| `PATCH /booking/:id` | обе даты сразу | checkin `2025-12-01`, checkout `2025-11-15` | 400 | 200 |
