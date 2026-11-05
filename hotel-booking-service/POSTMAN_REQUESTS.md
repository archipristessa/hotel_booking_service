# Postman: запросы к REST API

Файл содержит метод, URL и JSON-тело каждого запроса для ручного выполнения
в Postman. Те же запросы есть в готовой коллекции
`postman/HotelBooking.postman_collection.json`.

Базовый URL — `http://localhost:8080`. Приложение запускается из каталога
проекта:

```bash
./mvnw spring-boot:run
```

При первом запуске на пустой базе создаются демо-данные.

## Состав

- 4 подготовительных запроса — id типа номера и клиента;
- 15 методов REST API;
- 4 ошибочных сценария — `400`, `404`, `409`.

Итого 23 запроса.

## Идентификаторы в примерах

| Что | Id | Значение |
|---|---|---|
| `hotelId` | `1` | Grand Hotel, Москва |
| `roomTypeId` | `1` | Стандарт |
| `roomId` | `2` | номер 102, вместимость 2, 3800 руб. |
| `roomId` для PUT | `5` | номер 401, вместимость 2, 5200 руб. |
| `clientId` | `1` | Иван Петров |
| `bookingId` для GET | `1` | подтверждённая бронь |
| `bookingId` для cancel | `3` | подтверждённая бронь Марии |

---

# Часть 1. Подготовительные запросы

Запросы возвращают существующие идентификаторы, которые используются
в части 2.

## 1. Получить типы номеров

```text
GET http://localhost:8080/api/room-types
```

Ожидается `200 OK`. В ответе список типов, например:

```json
[
  {"id": 1, "name": "Стандарт"},
  {"id": 2, "name": "Комфорт"},
  {"id": 3, "name": "Семейный"},
  {"id": 4, "name": "Люкс"},
  {"id": 5, "name": "Президентский"}
]
```

В примерах используется `roomTypeId = 1`.

## 2. Получить клиентов

```text
GET http://localhost:8080/api/clients
```

Ожидается `200 OK` со списком клиентов. В примерах используется
`clientId = 1` (Иван Петров).

## 3. Создать тип номера (необязательно)

```text
POST http://localhost:8080/api/room-types
Content-Type: application/json
```

Body:

```json
{
  "name": "Апартаменты"
}
```

Ожидается `201 Created`; `id` нового типа можно использовать как `roomTypeId`.

> При повторном выполнении тип уже существует → `409`. Это ожидаемо.

## 4. Создать клиента (необязательно)

```text
POST http://localhost:8080/api/clients
Content-Type: application/json
```

Body:

```json
{
  "firstName": "Мария",
  "lastName": "Иванова",
  "email": "maria.demo@mail.ru"
}
```

Ожидается `201 Created`; `id` нового клиента можно использовать как `clientId`.

> При повторном выполнении email уже занят → `409`. Это ожидаемо.

---

# Часть 2. Методы REST API

## 1. GET /api/hotels — список отелей с фильтром

```text
GET http://localhost:8080/api/hotels?city=Москва
```

Ожидается `200 OK`:

```json
[
  {
    "id": 1,
    "name": "Grand Hotel",
    "city": "Москва",
    "address": "ул. Тверская, 1",
    "roomCount": 5
  }
]
```

Фильтр по части названия:

```text
GET http://localhost:8080/api/hotels?name=Grand
```

## 2. GET /api/hotels/{id} — отель по id

```text
GET http://localhost:8080/api/hotels/1
```

Ожидается `200 OK` с отелем Grand Hotel.

Если id не существует:

```text
GET http://localhost:8080/api/hotels/9999
```

Ожидается `404 Not Found`.

## 3. POST /api/hotels — создать отель

```text
POST http://localhost:8080/api/hotels
Content-Type: application/json
```

Body:

```json
{
  "name": "Demo Hotel",
  "city": "Москва",
  "address": "ул. Демонстрационная, 1"
}
```

Ожидается `201 Created`; `id` созданного отеля (в примере `6`) используется
в п. 4 и 5.

Пример ответа:

```json
{
  "id": 6,
  "name": "Demo Hotel",
  "city": "Москва",
  "address": "ул. Демонстрационная, 1",
  "roomCount": 0
}
```

## 4. PUT /api/hotels/{id} — изменить отель

```text
PUT http://localhost:8080/api/hotels/6
Content-Type: application/json
```

Body:

```json
{
  "name": "Demo Hotel & Spa",
  "city": "Москва",
  "address": "ул. Демонстрационная, 1"
}
```

Ожидается `200 OK` с изменённым названием.

> `6` — id из ответа POST /api/hotels (п. 3).

## 5. DELETE /api/hotels/{id} — удалить отель

```text
DELETE http://localhost:8080/api/hotels/6
```

Ожидается `204 No Content`.

Удаление возможно, только если у отеля нет номеров и броней, поэтому
в примере удаляется Demo Hotel из п. 3.

Удаление отеля с бронями:

```text
DELETE http://localhost:8080/api/hotels/1
```

Ожидается `409 Conflict`:

```json
{
  "error": "BUSINESS_RULE_VIOLATION",
  "message": "Нельзя удалить отель 'Grand Hotel': по нему есть бронирования"
}
```

## 6. GET /api/hotels/{id}/rooms — номера отеля с фильтром

```text
GET http://localhost:8080/api/hotels/1/rooms?capacity=2&minPrice=3000&maxPrice=7000
```

Ожидается `200 OK` — номера Grand Hotel вместимостью от 2, ценой 3000–7000,
отсортированные по цене.

Пример ответа:

```json
[
  {
    "id": 2,
    "number": "102",
    "capacity": 2,
    "pricePerNight": 3800.00,
    "hotelId": 1,
    "hotelName": "Grand Hotel",
    "roomTypeId": 1,
    "roomTypeName": "Стандарт"
  },
  {
    "id": 1,
    "number": "101",
    "capacity": 2,
    "pricePerNight": 4200.00,
    "hotelId": 1,
    "hotelName": "Grand Hotel",
    "roomTypeId": 1,
    "roomTypeName": "Стандарт"
  }
]
```

## 7. POST /api/hotels/{id}/rooms — создать номер

```text
POST http://localhost:8080/api/hotels/1/rooms
Content-Type: application/json
```

Body:

```json
{
  "number": "701",
  "roomTypeId": 1,
  "capacity": 2,
  "pricePerNight": 6000
}
```

Ожидается `201 Created`; `id` нового номера — в примере `22`.

Пример ответа:

```json
{
  "id": 22,
  "number": "701",
  "capacity": 2,
  "pricePerNight": 6000.00,
  "hotelId": 1,
  "hotelName": "Grand Hotel",
  "roomTypeId": 1,
  "roomTypeName": "Стандарт"
}
```

## 8. PUT /api/rooms/{id} — изменить номер

```text
PUT http://localhost:8080/api/rooms/5
Content-Type: application/json
```

Body:

```json
{
  "number": "401",
  "roomTypeId": 1,
  "capacity": 2,
  "pricePerNight": 5400
}
```

Ожидается `200 OK`.

Номер 5 — Grand Hotel 401, у него только завершённая бронь, поэтому
изменение разрешено. При активной броне сервис вернёт `409`.

## 9. GET /api/rooms/available — свободные номера

```text
GET http://localhost:8080/api/rooms/available?hotelId=1&checkIn=2027-05-10&checkOut=2027-05-15&guestCount=2
```

Ожидается `200 OK` — только свободные номера Grand Hotel на эти даты,
подходящие по вместимости, отсортированные по цене.

## 10. POST /api/bookings — создать бронирование

```text
POST http://localhost:8080/api/bookings
Content-Type: application/json
```

Body:

```json
{
  "clientId": 1,
  "roomId": 2,
  "checkIn": "2027-05-10",
  "checkOut": "2027-05-15",
  "guestCount": 2
}
```

Ожидается `201 Created`; `bookingId` из ответа (в примере `26`) используется
в п. 11 и 13.

Пример ответа:

```json
{
  "bookingId": 26,
  "clientId": 1,
  "clientName": "Иван Петров",
  "roomId": 2,
  "roomNumber": "102",
  "hotelId": 1,
  "hotelName": "Grand Hotel",
  "checkIn": "2027-05-10",
  "checkOut": "2027-05-15",
  "guestCount": 2,
  "nights": 5,
  "pricePerNight": 3800.00,
  "total": 19000.00,
  "status": "CREATED"
}
```

## 11. GET /api/bookings/{id} — бронь по id

```text
GET http://localhost:8080/api/bookings/1
```

Ожидается `200 OK` — бронь с `nights`, `pricePerNight`, `total`, `status`.

Если id не существует:

```text
GET http://localhost:8080/api/bookings/9999
```

Ожидается `404 Not Found`.

## 12. GET /api/bookings — поиск броней

```text
GET http://localhost:8080/api/bookings?hotelId=1&status=CONFIRMED
```

Ожидается `200 OK` — подтверждённые брони Grand Hotel.

Фильтр по клиенту:

```text
GET http://localhost:8080/api/bookings?clientId=1
```

## 13. POST /api/bookings/{id}/confirm — подтвердить бронь

```text
POST http://localhost:8080/api/bookings/26/confirm
```

Ожидается `200 OK`, статус `CONFIRMED`.

> `26` — `bookingId` из ответа POST /api/bookings (п. 10).

## 14. POST /api/bookings/{id}/cancel — отменить бронь

```text
POST http://localhost:8080/api/bookings/3/cancel
```

Ожидается `200 OK`, статус `CANCELLED`.

Бронь 3 — подтверждённая бронь Марии. После отмены номер снова свободен
на эти даты.

> Для отмены брони из п. 10 подставляется её `bookingId`;
> подтверждение (п. 13) в этом случае не выполняется.

## 15. GET /api/bookings/statistics — статистика

```text
GET http://localhost:8080/api/bookings/statistics?hotelId=1
```

Ожидается `200 OK`:

```json
{
  "totalBookings": 10,
  "totalRevenue": 250000.00,
  "countByStatus": {
    "CREATED": 2,
    "CONFIRMED": 5,
    "COMPLETED": 1,
    "CANCELLED": 2
  }
}
```

Значения зависят от ранее выполненных операций создания, подтверждения
и отмены броней.

---

# Часть 3. Ошибочные сценарии

Первые два сценария выполняются после создания и подтверждения брони
(п. 10 и 13 части 2).

## 1. Пересечение дат → 409

```text
POST http://localhost:8080/api/bookings
Content-Type: application/json
```

Body — те же даты и номер, что в подтверждённой брони:

```json
{
  "clientId": 1,
  "roomId": 2,
  "checkIn": "2027-05-10",
  "checkOut": "2027-05-15",
  "guestCount": 2
}
```

Ожидается `409 Conflict`:

```json
{
  "error": "BUSINESS_RULE_VIOLATION",
  "message": "Номер 2 недоступен на период 2027-05-10 — 2027-05-15: уже есть активное бронирование на пересекающиеся даты"
}
```

## 2. Гостей больше вместимости → 400

```text
POST http://localhost:8080/api/bookings
Content-Type: application/json
```

Body:

```json
{
  "clientId": 1,
  "roomId": 2,
  "checkIn": "2027-06-10",
  "checkOut": "2027-06-15",
  "guestCount": 3
}
```

Номер 102 вмещает 2 гостей, поэтому ожидается `400 Bad Request`:

```json
{
  "error": "BUSINESS_RULE_VIOLATION",
  "message": "Номер вмещает 2 гостей, а запрошено 3"
}
```

## 3. Несуществующий отель → 404

```text
GET http://localhost:8080/api/hotels/9999
```

Ожидается `404 Not Found`:

```json
{
  "error": "ENTITY_NOT_FOUND",
  "message": "Отель с идентификатором 9999 не найден"
}
```

## 4. Неверные даты → 400

```text
POST http://localhost:8080/api/bookings
Content-Type: application/json
```

Body:

```json
{
  "clientId": 1,
  "roomId": 2,
  "checkIn": "2027-05-15",
  "checkOut": "2027-05-10",
  "guestCount": 2
}
```

Ожидается `400 Bad Request`.

---

# Часть 4. Устранение проблем

| Симптом | Решение |
|---|---|
| `Connection refused` | приложение не запущено: `./mvnw spring-boot:run` |
| `409` при повторном создании типа/клиента | данные уже существуют; очистить базу `./reset-db.sh` и перезапустить приложение |
| `400` при бронировании | проверить, что `checkOut` позже `checkIn`, а гостей не больше вместимости |
| `409` при бронировании | номер занят на эти даты; использовать другие даты или другой номер |
| `404` | проверить id в URL |
| пустой ответ | проверить `Body → raw → JSON` и заголовок `Content-Type: application/json` |

Очистка базы:

```bash
./reset-db.sh
```

После перезапуска приложения демо-данные создаются заново.
