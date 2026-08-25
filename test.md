# Результаты тестов Restful Booker

| Тест | API | Что проверяет | Результат |
|---|---|---|---|
| `createsTokenWithValidCredentials` | `POST /auth` | Валидные admin / password123, в ответе есть `token` |  |
| `rejectsWrongPassword` | `POST /auth` | Неверный пароль: 200, нет `token`, есть `reason` |  |
| `returnsBookingIdsWithoutFilters` | `GET /booking` | Без query: 200, список с `bookingid` |  |
| `filtersByFirstname` | `GET /booking` | `?firstname=` возвращает только целевую бронь |  |
| `filtersByLastname` | `GET /booking` | `?lastname=` возвращает только целевую бронь |  |
| `returnsListWhenFilteringByCheckinOnly` | `GET /booking` | `?checkin=` без имени: 200, список |  |
| `returnsListWhenFilteringByCheckoutOnly` | `GET /booking` | `?checkout=` без имени: 200, список |  |
| `filtersByCheckinRelativeToBookingDate` | `GET /booking` | Фильтр `checkin` относительно даты брони: `==` и `<` включают, `>` исключает | ✕ |
| `filtersByCheckoutRelativeToBookingDate` | `GET /booking` | Фильтр `checkout` относительно даты брони: `==` и `<` включают, `>` исключает | ✕ |
| `filtersByAllParameters` | `GET /booking` | `firstname` + `lastname` + `checkin` + `checkout` — только целевая бронь | ✕ |
| `returnsCreatedBookingById` | `GET /booking/:id` | GET созданной брони: поля совпадают с отправленными |  |
| `returnsNotFoundForUnknownId` | `GET /booking/:id` | Несуществующий id → 404 |  |
| `createsBookingAndReturnsIdWithPayload` | `POST /booking` | Валидное тело: 200, `bookingid` и эхо полей |  |
| `rejectsNegativeTotalprice` | `POST /booking` | `totalprice: -100` → 400 | ✕ |
| `rejectsCheckoutBeforeCheckin` | `POST /booking` | checkout раньше checkin → 400 | ✕ |
| `updatesAllFieldsThenGetMatches` | `PUT /booking/:id` | PUT всех полей (cookie), затем GET совпадает |  |
| `updatesWithBasicAuth` | `PUT /booking/:id` | PUT с Basic Auth → 200 |  |
| `rejectsUpdateWithoutAuth` | `PUT /booking/:id` | Без авторизации → 403 |  |
| `rejectsUnknownId` | `PUT /booking/:id` | Несуществующий id, валидный токен → 404 или 405 |  |
| `rejectsNegativeTotalprice` | `PUT /booking/:id` | `totalprice: -100` → 400 | ✕ |
| `rejectsCheckoutBeforeCheckin` | `PUT /booking/:id` | checkout раньше checkin → 400 | ✕ |
| `patchesAllFieldsThenGetMatches` | `PATCH /booking/:id` | PATCH всех полей (cookie), затем GET совпадает |  |
| `patchesOneFieldThenGetMatches[firstname]` | `PATCH /booking/:id` | PATCH только `firstname`, остальные поля без изменений |  |
| `patchesOneFieldThenGetMatches[lastname]` | `PATCH /booking/:id` | PATCH только `lastname`, остальные поля без изменений |  |
| `patchesOneFieldThenGetMatches[totalprice]` | `PATCH /booking/:id` | PATCH только `totalprice`, остальные поля без изменений |  |
| `patchesOneFieldThenGetMatches[depositpaid]` | `PATCH /booking/:id` | PATCH только `depositpaid`, остальные поля без изменений |  |
| `patchesOneFieldThenGetMatches[additionalneeds]` | `PATCH /booking/:id` | PATCH только `additionalneeds`, остальные поля без изменений |  |
| `patchesOneFieldThenGetMatches[bookingdates]` | `PATCH /booking/:id` | PATCH только `bookingdates`, остальные поля без изменений |  |
| `patchesWithBasicAuth` | `PATCH /booking/:id` | PATCH с Basic Auth → 200 |  |
| `rejectsPartialUpdateWithoutAuth` | `PATCH /booking/:id` | Без авторизации → 403 |  |
| `rejectsUnknownId` | `PATCH /booking/:id` | Несуществующий id, валидный токен → 404 или 405 |  |
| `rejectsNegativeTotalprice` | `PATCH /booking/:id` | `totalprice: -100` → 400 | ✕ |
| `rejectsCheckoutBeforeExistingCheckin` | `PATCH /booking/:id` | checkout раньше текущего checkin → 400 | ✕ |
| `rejectsCheckinAfterExistingCheckout` | `PATCH /booking/:id` | checkin позже текущего checkout → 400 | ✕ |
| `rejectsCheckoutBeforeCheckin` | `PATCH /booking/:id` | обе даты: checkin позже checkout → 400 | ✕ |
| `deletesBookingWithTokenCookie` | `DELETE /booking/:id` | Cookie-токен → 201, затем GET → 404 |  |
| `deletesBookingWithBasicAuth` | `DELETE /booking/:id` | Basic Auth → 201 |  |
| `rejectsDeleteWithoutAuth` | `DELETE /booking/:id` | Без авторизации → 403 |  |
| `rejectsUnknownId` | `DELETE /booking/:id` | Несуществующий id, валидный токен → 404 или 405 |  |
| `pingReturnsCreated` | `GET /ping` | Health check → 201, тело `Created` |  |
| `CreateToken additional` | `POST /auth` | Нет/null username и password; лишнее поле |  |
| `GetBookingIds additional` | `GET /booking` | Неизвестный query-параметр; невалидная дата в `checkin`/`checkout` → 400 | ✕ |
| `CreateBooking additional` | `POST /booking` | Лишнее поле, нет optional; невалидные типы/`null`/отсутствие полей; `not-a-date` → 400 | ✕ |
| `UpdateBooking additional` | `PUT /booking/:id` | Битый токен; лишнее поле; невалидные типы/`null`; `not-a-date` → 400 | ✕ |
| `PartialUpdateBooking additional` | `PATCH /booking/:id` | Битый токен; лишнее поле; `null` и невалидные типы полей тела → 400 | ✕ |
