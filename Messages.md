# Messages API - Dokumentacja

API dla systemu wiadomości w reComm. Obsługuje wiadomości grupowe i prywatne z dostarczaniem w czasie rzeczywistym.

## Spis treści

- [Wiadomości grupowe](#wiadomości-grupowe)
  - [SEND_GROUP_MESSAGE](#send_group_message)
  - [GET_GROUP_MESSAGES](#get_group_messages)
- [Wiadomości prywatne](#wiadomości-prywatne)
  - [SEND_PRIVATE_MESSAGE](#send_private_message)
  - [GET_PRIVATE_MESSAGES](#get_private_messages)
- [Kompatybilność wsteczna](#kompatybilność-wsteczna)
- [Notyfikacje](#notyfikacje)

---

## Wiadomości grupowe

### SEND_GROUP_MESSAGE

Wysyła wiadomość do grupy. Nadawca musi być członkiem grupy.

**Request:**
```json
{
  "method": "SEND_GROUP_MESSAGE",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "groupId": "550e8400-e29b-41d4-a716-446655440000",
    "content": "Hello everyone!"
  }
}
```

**Response (Success - 200):**
```json
{
  "code": 200,
  "message": "Group message sent successfully",
  "messageId": "660e8400-e29b-41d4-a716-446655440000"
}
```

**Response (Error - 404):**
```json
{
  "code": 404,
  "message": "Group not found"
}
```

**Response (Error - 403):**
```json
{
  "code": 403,
  "message": "Not a group member"
}
```

**Behavior:**
- Sprawdza czy nadawca istnieje
- Sprawdza czy grupa istnieje
- Sprawdza czy nadawca jest członkiem grupy
- Zapisuje wiadomość w bazie
- Wysyła notyfikację `NEW_GROUP_MESSAGE` do wszystkich członków grupy (oprócz nadawcy)

---

### GET_GROUP_MESSAGES

Pobiera wiadomości z grupy. Użytkownik musi być członkiem grupy.

**Request (podstawowy - ostatnie 100 wiadomości):**
```json
{
  "method": "GET_GROUP_MESSAGES",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "groupId": "550e8400-e29b-41d4-a716-446655440000"
  }
}
```

**Request (z filtrowaniem):**
```json
{
  "method": "GET_GROUP_MESSAGES",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "groupId": "550e8400-e29b-41d4-a716-446655440000",
    "since": 1638360000,
    "limit": 50,
    "offset": 0
  }
}
```

**Parametry:**
- `groupId` (wymagane) - UUID grupy
- `since` (opcjonalne) - timestamp Unix, wiadomości od tego czasu
- `limit` (opcjonalne) - maksymalna liczba wiadomości (domyślnie: 100)
- `offset` (opcjonalne) - przesunięcie dla paginacji (domyślnie: 0)

**Response (Success - 200):**
```json
{
  "code": 200,
  "messages": [
    {
      "messageId": "660e8400-e29b-41d4-a716-446655440000",
      "senderId": "770e8400-e29b-41d4-a716-446655440000",
      "receiverId": "550e8400-e29b-41d4-a716-446655440000",
      "type": "GROUP",
      "content": "Hello everyone!",
      "sentAt": 1638360100,
      "deliveredAt": 1638360100
    }
  ],
  "count": 1
}
```

**Response (Error - 403):**
```json
{
  "code": 403,
  "message": "Not a group member"
}
```

**Behavior:**
- Wiadomości sortowane od najnowszych
- Jeśli nie podano `since`, pobiera wiadomości z ostatnich 30 dni
- Paginacja umożliwia pobieranie starszych wiadomości

---

## Wiadomości prywatne

### SEND_PRIVATE_MESSAGE

Wysyła wiadomość prywatną do znajomego. Użytkownicy muszą być znajomymi.

**Request:**
```json
{
  "method": "SEND_PRIVATE_MESSAGE",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "receiverUsername": "bob",
    "content": "Hey Bob, how are you?"
  }
}
```

**Response (Success - 200):**
```json
{
  "code": 200,
  "message": "Private message sent successfully",
  "messageId": "660e8400-e29b-41d4-a716-446655440000"
}
```

**Response (Error - 404):**
```json
{
  "code": 404,
  "message": "User not found"
}
```

**Response (Error - 400):**
```json
{
  "code": 400,
  "message": "Users are not friends"
}
```

**Behavior:**
- Sprawdza czy nadawca istnieje
- Sprawdza czy odbiorca istnieje (po username)
- Sprawdza czy użytkownicy są znajomymi
- Zapisuje wiadomość w bazie
- Wysyła notyfikację `NEW_PRIVATE_MESSAGE` do odbiorcy

---

### GET_PRIVATE_MESSAGES

Pobiera prywatną konwersację z danym użytkownikiem. Użytkownicy muszą być znajomymi.

**Request (podstawowy - ostatnie 100 wiadomości):**
```json
{
  "method": "GET_PRIVATE_MESSAGES",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "otherUsername": "bob"
  }
}
```

**Request (z filtrowaniem):**
```json
{
  "method": "GET_PRIVATE_MESSAGES",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "otherUsername": "bob",
    "since": 1638360000,
    "limit": 50,
    "offset": 0
  }
}
```

**Parametry:**
- `otherUsername` (wymagane) - nazwa użytkownika drugiej osoby w konwersacji
- `since` (opcjonalne) - timestamp Unix, wiadomości od tego czasu
- `limit` (opcjonalne) - maksymalna liczba wiadomości (domyślnie: 100)
- `offset` (opcjonalne) - przesunięcie dla paginacji (domyślnie: 0)

**Response (Success - 200):**
```json
{
  "code": 200,
  "messages": [
    {
      "messageId": "660e8400-e29b-41d4-a716-446655440000",
      "senderId": "770e8400-e29b-41d4-a716-446655440000",
      "receiverId": "880e8400-e29b-41d4-a716-446655440000",
      "type": "PRIVATE",
      "content": "Hey Bob, how are you?",
      "sentAt": 1638360100,
      "deliveredAt": 1638360100
    },
    {
      "messageId": "990e8400-e29b-41d4-a716-446655440000",
      "senderId": "880e8400-e29b-41d4-a716-446655440000",
      "receiverId": "770e8400-e29b-41d4-a716-446655440000",
      "type": "PRIVATE",
      "content": "I'm good, thanks! And you?",
      "sentAt": 1638360200,
      "deliveredAt": 1638360200
    }
  ],
  "count": 2
}
```

**Response (Error - 400):**
```json
{
  "code": 400,
  "message": "Users are not friends"
}
```

**Behavior:**
- Wiadomości sortowane od najnowszych
- Pokazuje wiadomości w obie strony (wysłane i otrzymane)
- Jeśli nie podano `since`, pobiera wiadomości z ostatnich 30 dni
- Paginacja umożliwia pobieranie starszych wiadomości

---

## Kompatybilność wsteczna

### SEND_MESSAGE

Alias dla `SEND_GROUP_MESSAGE` - zachowany dla kompatybilności wstecznej.

**Request:**
```json
{
  "method": "SEND_MESSAGE",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "groupId": "550e8400-e29b-41d4-a716-446655440000",
    "content": "Hello everyone!"
  }
}
```

Zachowuje się identycznie jak `SEND_GROUP_MESSAGE`.

---

### GET_RECENT_MESSAGES

Uproszczona wersja `GET_GROUP_MESSAGES` - pobiera ostatnie wiadomości z grupy.

**Request:**
```json
{
  "method": "GET_RECENT_MESSAGES",
  "body": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "groupId": "550e8400-e29b-41d4-a716-446655440000",
    "limit": 50
  }
}
```

Pobiera ostatnie wiadomości (domyślnie z ostatnich 30 dni).

---

## Notyfikacje

### NEW_GROUP_MESSAGE

Wysyłana do wszystkich członków grupy (oprócz nadawcy) gdy ktoś wyśle wiadomość grupową.

**Format:**
```json
{
  "type": "NEW_GROUP_MESSAGE",
  "messageId": "660e8400-e29b-41d4-a716-446655440000",
  "senderId": "770e8400-e29b-41d4-a716-446655440000",
  "groupId": "550e8400-e29b-41d4-a716-446655440000",
  "content": "Hello everyone!",
  "sentAt": 1638360100
}
```

---

### NEW_PRIVATE_MESSAGE

Wysyłana do odbiorcy gdy ktoś wyśle wiadomość prywatną.

**Format:**
```json
{
  "type": "NEW_PRIVATE_MESSAGE",
  "messageId": "660e8400-e29b-41d4-a716-446655440000",
  "senderId": "770e8400-e29b-41d4-a716-446655440000",
  "content": "Hey Bob, how are you?",
  "sentAt": 1638360100
}
```

---

## Przykładowe scenariusze użycia

### Scenariusz 1: Czat grupowy

1. Alice tworzy grupę "Team"
2. Alice dodaje Boba i Charlie do grupy
3. Alice wysyła wiadomość do grupy (SEND_GROUP_MESSAGE)
4. Bob i Charlie otrzymują notyfikację NEW_GROUP_MESSAGE
5. Bob pobiera historię wiadomości (GET_GROUP_MESSAGES)

### Scenariusz 2: Prywatna konwersacja

1. Alice i Bob są znajomymi
2. Alice wysyła prywatną wiadomość do Boba (SEND_PRIVATE_MESSAGE)
3. Bob otrzymuje notyfikację NEW_PRIVATE_MESSAGE
4. Bob odpowiada (SEND_PRIVATE_MESSAGE)
5. Alice pobiera historię konwersacji (GET_PRIVATE_MESSAGES)

### Scenariusz 3: Paginacja wiadomości

1. Grupa ma 500 wiadomości
2. Użytkownik pobiera pierwsze 100: `GET_GROUP_MESSAGES` z `limit=100, offset=0`
3. Użytkownik przewija w górę i pobiera kolejne 100: `limit=100, offset=100`
4. I tak dalej...

---

## Limity i ograniczenia

- **Domyślny limit wiadomości**: 100 (zwiększone z 50 zgodnie z wymaganiami)
- **Maksymalny okres bez `since`**: 30 dni
- **Długość treści wiadomości**: bez ograniczeń (zalecane max 10000 znaków dla wydajności)
- **Dostęp do wiadomości**: tylko dla członków grup / znajomych
- **Live delivery**: wymaga aktywnego połączenia (WebSocket-like przez TCP)

---

## Bezpieczeństwo

- Wszystkie endpointy wymagają ważnego tokena JWT
- Użytkownik może czytać/wysyłać wiadomości tylko w grupach, w których jest członkiem
- Użytkownik może czytać/wysyłać prywatne wiadomości tylko do znajomych
- Wiadomości są natychmiast dostarczane do połączonych użytkowników
- Niepołączeni użytkownicy otrzymają wiadomości jako powiadomienia przy następnym połączeniu

---

## Format wiadomości

### Message Object

```json
{
  "messageId": "string (UUID)",
  "senderId": "string (UUID)",
  "receiverId": "string (UUID)",
  "type": "PRIVATE | GROUP",
  "content": "string",
  "sentAt": "number (Unix timestamp)",
  "deliveredAt": "number (Unix timestamp)"
}
```

**Pola:**
- `messageId` - unikalny identyfikator wiadomości
- `senderId` - UUID nadawcy
- `receiverId` - UUID odbiorcy (użytkownika dla PRIVATE, grupy dla GROUP)
- `type` - typ wiadomości (PRIVATE lub GROUP)
- `content` - treść wiadomości
- `sentAt` - timestamp wysłania
- `deliveredAt` - timestamp dostarczenia (obecnie identyczny z sentAt)

---

## Kody błędów

- `200` - Sukces
- `400` - Błąd walidacji (brak wymaganych pól, złe UUID, nie są znajomymi)
- `401` - Brak autoryzacji (brak tokena lub nieprawidłowy token)
- `403` - Brak uprawnień (nie jest członkiem grupy)
- `404` - Nie znaleziono (użytkownik lub grupa nie istnieje)
- `500` - Błąd serwera