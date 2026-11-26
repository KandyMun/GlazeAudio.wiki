# 4. API specifikacija

## 4.1. Specifikacija ir autentifikacija

API aprašytas OpenAPI 3.0 formatu atskirame faile [`docs/api-spec.yaml`](https://github.com/KandyMun/GlazeAudio/blob/main/docs/api-spec.yaml). Specifikacijoje aprašyti visi 29 metodai, jų parametrai, duomenų schemos, galimi atsako kodai ir kiekvieno atsako kodo pavyzdys (iš viso 111 atsako kodų). Pavyzdžiai – tikros užklausos ir atsakymai, įrašyti iš veikiančio API su demonstraciniais duomenimis.

Specifikaciją patogiai skaityti galima [Swagger Editor](https://editor.swagger.io/?url=https://raw.githubusercontent.com/KandyMun/GlazeAudio/main/docs/api-spec.yaml) įrankiu (atidaro failą iš saugyklos) arba importuoti į Postman.

Prisijungus (`POST /api/auth/login`) arba užsiregistravus grąžinamas prieigos žetonas (JWT, galioja 15 min.) ir atnaujinimo žetonas (galioja 7 d.). Prieigos žetone yra naudotojo id (`sub`), vardas (`name`) ir rolė (`role`). Apsaugotoms užklausoms siunčiama antraštė `Authorization: Bearer <žetonas>`. Pasibaigus prieigos žetono galiojimui, naujas gaunamas su `POST /api/auth/refresh`.

Sąrašai puslapiuojami parametrais `page` ir `pageSize` (iki 50) ir filtruojami užklausos parametrais. Kiekvienas resursas ir sąrašo puslapis turi `_links` objektą su nuorodomis į susijusius veiksmus (hipermedija).

## 4.2. Atsako kodai

| Kodas | Reikšmė |
|---|---|
| `200 OK` | Užklausa įvykdyta, grąžinamas resursas arba sąrašo puslapis. |
| `201 Created` | Resursas sukurtas; antraštė `Location` nurodo jo adresą. |
| `204 No Content` | Veiksmas (ištrynimas, atsijungimas, slaptažodžio keitimas) įvykdytas, atsakymas be turinio. |
| `400 Bad Request` | Neįmanoma perskaityti JSON arba neteisingas užklausos parametras (pvz. `pageSize=500`). |
| `401 Unauthorized` | Nėra prieigos žetono, jis neteisingas arba nebegalioja (prisijungiant – neteisingas vardas ar slaptažodis). |
| `403 Forbidden` | Prisijungta, bet veiksmas neleidžiamas: tik administratoriui arba resursas priklauso kitam naudotojui. |
| `404 Not Found` | Resursas (arba jo albumas ar daina) neegzistuoja. |
| `409 Conflict` | Dublikatas: vardas ar el. paštas užimtas, arba daina jau įvertinta. |
| `422 Unprocessable Entity` | Duomenys nepraėjo validacijos; laukas `errors` nurodo klaidas kiekvienam laukui. |

## 4.3. Metodų sąrašas

| Metodas | Kelias | Kas gali | Atsako kodai |
|---|---|---|---|
| GET | `/api` | visi | 200 |
| POST | `/api/auth/register` | visi | 201, 400, 409, 422 |
| POST | `/api/auth/login` | visi | 200, 400, 401, 422 |
| POST | `/api/auth/refresh` | visi (su atnaujinimo žetonu) | 200, 400, 401, 422 |
| POST | `/api/auth/logout` | visi (su atnaujinimo žetonu) | 204, 400, 422 |
| GET | `/api/auth/me` | prisijungęs naudotojas | 200, 401 |
| PUT | `/api/auth/password` | prisijungęs naudotojas | 204, 400, 401, 422 |
| GET | `/api/albums` | visi | 200, 400 |
| GET | `/api/albums/{albumId}` | visi | 200, 404 |
| GET | `/api/albums/{albumId}/overview` | visi | 200, 404 |
| POST | `/api/albums` | administratorius | 201, 400, 401, 403, 422 |
| PUT | `/api/albums/{albumId}` | administratorius | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/albums/{albumId}` | administratorius | 204, 401, 403, 404 |
| GET | `/api/albums/{albumId}/songs` | visi | 200, 400, 404 |
| GET | `/api/albums/{albumId}/songs/{songId}` | visi | 200, 404 |
| POST | `/api/albums/{albumId}/songs` | administratorius | 201, 400, 401, 403, 404, 422 |
| PUT | `/api/albums/{albumId}/songs/{songId}` | administratorius | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/albums/{albumId}/songs/{songId}` | administratorius | 204, 401, 403, 404 |
| GET | `/api/albums/{albumId}/songs/{songId}/reviews` | visi | 200, 400, 404 |
| GET | `/api/albums/{albumId}/songs/{songId}/reviews/{reviewId}` | visi | 200, 404 |
| POST | `/api/albums/{albumId}/songs/{songId}/reviews` | prisijungęs naudotojas | 201, 400, 401, 404, 409, 422 |
| PUT | `/api/albums/{albumId}/songs/{songId}/reviews/{reviewId}` | autorius arba administratorius | 200, 400, 401, 403, 404, 422 |
| DELETE | `/api/albums/{albumId}/songs/{songId}/reviews/{reviewId}` | autorius arba administratorius | 204, 401, 403, 404 |
| GET | `/api/users` | administratorius | 200, 400, 401, 403 |
| GET | `/api/users/{userId}` | visi | 200, 404 |
| GET | `/api/users/{userId}/reviews` | visi | 200, 400, 404 |
| POST | `/api/users` | administratorius | 201, 400, 401, 403, 409, 422 |
| PUT | `/api/users/{userId}` | pats naudotojas arba administratorius | 200, 400, 401, 403, 404, 409, 422 |
| DELETE | `/api/users/{userId}` | pats naudotojas arba administratorius | 204, 401, 403, 404 |

## 4.4. Metodų naudojimo pavyzdžiai

Kiekvienam metodui pateikiamas sėkmingos užklausos pavyzdys ir kiekvieno klaidos kodo pavyzdys – paspauskite, kad išskleistumėte. Tie patys pavyzdžiai yra [`docs/api-spec.yaml`](https://github.com/KandyMun/GlazeAudio/blob/main/docs/api-spec.yaml). Atsakymuose sąrašai sutrumpinti iki vieno elemento, iš `_links` paliktos dvi pirmos nuorodos, žetonai sutrumpinti, adresai pateikti be serverio dalies.

### 4.4.1. Autentifikacija

#### `GET /api`

API pradžios taškas su nuorodomis į pagrindinius resursus. Kas gali: visi. Atsako kodai: `200`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api
```

```http
HTTP/1.1 200 OK

{
  "name": "GlazeAudio API",
  "version": "v1",
  "_links": {
    "self": {
      "href": "/api",
      "method": "GET"
    },
    "albums": {
      "href": "/api/albums",
      "method": "GET"
    }
  }
}
```

</details>

#### `POST /api/auth/register`

Sukuria paskyrą (rolė User) ir iš karto grąžina žetonus. Kas gali: visi. Atsako kodai: `201`, `400`, `409`, `422`.

<details><summary>Sėkmingas atvejis → <code>201 Created</code></summary>

```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "new_listener",
  "email": "new_listener@example.com",
  "password": "Listening123!",
  "bio": "Mostly jazz."
}
```

```http
HTTP/1.1 201 Created
Location: /api/users/7

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5…",
  "accessTokenExpiresAt": "2026-11-12T21:32:16.1207792Z",
  "refreshToken": "Kdc25aUgiuhew4N6EuCfD1ra…",
  "refreshTokenExpiresAt": "2026-11-19T21:17:16.1210174Z",
  "user": {
    "id": 7,
    "username": "new_listener",
    "email": "new_listener@example.com",
    "role": "User",
    "bio": "Mostly jazz.",
    "createdAt": "2026-11-12T21:17:16.0567799Z",
    "reviewCount": 0
  },
  "tokenType": "Bearer"
}
```

</details>

<details><summary>Vardas užimtas → <code>409 Conflict</code></summary>

```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "mantas",
  "email": "other@example.com",
  "password": "Listening123!"
}
```

```http
HTTP/1.1 409 Conflict

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.10",
  "title": "Username already taken.",
  "status": 409,
  "detail": "The username 'mantas' is already in use."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/auth/register
Content-Type: application/json

{
  "username": "x",
  "email": "not-an-email",
  "password": "123"
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "username": [
      "The field Username must be a string with a minimum length of 3 and a maximum length of 50."
    ],
    "email": [
      "The Email field is not a valid e-mail address."
    ],
    "password": [
      "The field Password must be a string with a minimum length of 8 and a maximum length of 100."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/auth/register
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `POST /api/auth/login`

Prisijungimas naudotojo vardu (arba el. paštu) ir slaptažodžiu. Kas gali: visi. Atsako kodai: `200`, `400`, `401`, `422`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
POST /api/auth/login
Content-Type: application/json

{
  "login": "new_listener",
  "password": "Listening123!"
}
```

```http
HTTP/1.1 200 OK

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5…",
  "accessTokenExpiresAt": "2026-11-12T21:32:16.2570528Z",
  "refreshToken": "7HQXjLg5IpYjzxswC_4u2ozv…",
  "refreshTokenExpiresAt": "2026-11-19T21:17:16.2573293Z",
  "user": {
    "id": 7,
    "username": "new_listener",
    "email": "new_listener@example.com",
    "role": "User",
    "bio": "Mostly jazz.",
    "createdAt": "2026-11-12T21:17:16.056779Z",
    "reviewCount": 0
  },
  "tokenType": "Bearer"
}
```

</details>

<details><summary>Neteisingas slaptažodis → <code>401 Unauthorized</code></summary>

```http
POST /api/auth/login
Content-Type: application/json

{
  "login": "new_listener",
  "password": "wrong-password"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Invalid login or password.",
  "status": 401,
  "detail": "Check your username/email and password."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/auth/login
Content-Type: application/json

{
  "login": "",
  "password": ""
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "login": [
      "The Login field is required."
    ],
    "password": [
      "The Password field is required."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/auth/login
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `POST /api/auth/refresh`

Pakeičia atnaujinimo žetoną nauja prieigos ir atnaujinimo žetonų pora. Kas gali: visi (su atnaujinimo žetonu). Atsako kodai: `200`, `400`, `401`, `422`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
POST /api/auth/refresh
Content-Type: application/json

{
  "refreshToken": "7HQXjLg5IpYjzxswC_4u2ozv…"
}
```

```http
HTTP/1.1 200 OK

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5…",
  "accessTokenExpiresAt": "2026-11-12T21:32:16.3814925Z",
  "refreshToken": "eZMrM0Dbf9JC-TsqOyDn4jOi…",
  "refreshTokenExpiresAt": "2026-11-19T21:17:16.3817441Z",
  "user": {
    "id": 7,
    "username": "new_listener",
    "email": "new_listener@example.com",
    "role": "User",
    "bio": "Mostly jazz.",
    "createdAt": "2026-11-12T21:17:16.056779Z",
    "reviewCount": 0
  },
  "tokenType": "Bearer"
}
```

</details>

<details><summary>Pakartotinai panaudotas senas atnaujinimo žetonas → <code>401 Unauthorized</code></summary>

```http
POST /api/auth/refresh
Content-Type: application/json

{
  "refreshToken": "7HQXjLg5IpYjzxswC_4u2ozv…"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Refresh token was already used.",
  "status": 401,
  "detail": "For safety all sessions were logged out. Log in again."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/auth/refresh
Content-Type: application/json

{
  "refreshToken": ""
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "refreshToken": [
      "The RefreshToken field is required."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/auth/refresh
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `POST /api/auth/logout`

Atsijungimas: atšaukia atnaujinimo žetoną. Kas gali: visi (su atnaujinimo žetonu). Atsako kodai: `204`, `400`, `422`.

<details><summary>Sėkmingas atvejis → <code>204 No Content</code></summary>

```http
POST /api/auth/logout
Content-Type: application/json

{
  "refreshToken": "_qQpEsZTLXwAYPv6lgWekg5E…"
}
```

```http
HTTP/1.1 204 No Content
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/auth/logout
Content-Type: application/json

{
  "refreshToken": ""
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "refreshToken": [
      "The RefreshToken field is required."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/auth/logout
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `GET /api/auth/me`

Prisijungusio naudotojo duomenys. Kas gali: prisijungęs naudotojas. Atsako kodai: `200`, `401`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/auth/me
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 200 OK

{
  "id": 7,
  "username": "new_listener",
  "email": "new_listener@example.com",
  "role": "User",
  "bio": "Mostly jazz.",
  "createdAt": "2026-11-12T21:17:16.056779Z",
  "reviewCount": 0,
  "_links": {
    "self": {
      "href": "/api/users/7",
      "method": "GET"
    },
    "update": {
      "href": "/api/users/7",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Be žetono → <code>401 Unauthorized</code></summary>

```http
GET /api/auth/me
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

#### `PUT /api/auth/password`

Slaptažodžio keitimas; atšaukia visus naudotojo atnaujinimo žetonus. Kas gali: prisijungęs naudotojas. Atsako kodai: `204`, `400`, `401`, `422`.

<details><summary>Sėkmingas atvejis → <code>204 No Content</code></summary>

```http
PUT /api/auth/password
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "currentPassword": "Listening123!",
  "newPassword": "Listening456!"
}
```

```http
HTTP/1.1 204 No Content
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
PUT /api/auth/password
Content-Type: application/json

{
  "currentPassword": "GlazeAudio123!",
  "newPassword": "Listening456!"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Neteisingas dabartinis slaptažodis → <code>422 Unprocessable Entity</code></summary>

```http
PUT /api/auth/password
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "currentPassword": "nope-nope",
  "newPassword": "Listening789!"
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "currentPassword": [
      "The current password is wrong."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
PUT /api/auth/password
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

### 4.4.2. Albumai

#### `GET /api/albums`

Albumų sąrašas su puslapiavimu ir filtrais. Kas gali: visi. Atsako kodai: `200`, `400`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums?page=1&pageSize=2&fromYear=2010
```

```http
HTTP/1.1 200 OK

{
  "items": [
    {
      "id": 2,
      "title": "Random Access Memories",
      "artist": "Daft Punk",
      "releaseYear": 2013,
      "genre": "Electronic / Disco",
      "coverUrl": "/covers/ink-speckle.jpg",
      "songCount": 4,
      "reviewCount": 5,
      "averageRating": 3.95
    }
  ],
  "page": 1,
  "pageSize": 2,
  "totalCount": 3,
  "totalPages": 2,
  "_links": {
    "self": {
      "href": "/api/albums?fromYear=2010&page=1&pageSize=2",
      "method": "GET"
    },
    "first": {
      "href": "/api/albums?fromYear=2010&page=1&pageSize=2",
      "method": "GET"
    }
  }
}
```

</details>

<details><summary>Neteisingas puslapiavimas → <code>400 Bad Request</code></summary>

```http
GET /api/albums?pageSize=500
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Invalid query parameters.",
  "status": 400,
  "errors": {
    "pageSize": [
      "pageSize must be between 1 and 50."
    ]
  }
}
```

</details>

#### `GET /api/albums/{albumId}`

Vieno albumo duomenys. Kas gali: visi. Atsako kodai: `200`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums/1
```

```http
HTTP/1.1 200 OK

{
  "id": 1,
  "title": "OK Computer",
  "artist": "Radiohead",
  "releaseYear": 1997,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/cobalt-drip.jpg",
  "songCount": 4,
  "reviewCount": 8,
  "averageRating": 4.3125,
  "_links": {
    "self": {
      "href": "/api/albums/1",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/1",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/albums/999
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Album not found.",
  "status": 404,
  "detail": "Album with id 999 does not exist."
}
```

</details>

#### `GET /api/albums/{albumId}/overview`

Albumo apžvalga: albumas, dainos, statistika ir naujausi atsiliepimai. Kas gali: visi. Atsako kodai: `200`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums/5/overview
```

```http
HTTP/1.1 200 OK

{
  "album": {
    "id": 5,
    "title": "Currents",
    "artist": "Tame Impala",
    "releaseYear": 2015,
    "genre": "Psychedelic Pop",
    "coverUrl": "/covers/plum-flow.jpg"
  },
  "stats": {
    "songCount": 3,
    "reviewCount": 3,
    "totalDurationSeconds": 1001,
    "averageRating": 4,
    "aspectAverages": {
      "lyrics": 3.33,
      "melody": 4.67,
      "mood": 4.33,
      "expressiveness": 3.67
    }
  },
  "songs": [
    {
      "id": 17,
      "trackNumber": 1,
      "title": "Let It Happen",
      "durationSeconds": 467,
      "reviewCount": 1,
      "averageRating": 4.5
    }
  ],
  "topRatedSong": {
    "id": 17,
    "trackNumber": 1,
    "title": "Let It Happen",
    "durationSeconds": 467,
    "reviewCount": 1,
    "averageRating": 4.5
  },
  "latestReviews": [
    {
      "id": 25,
      "songId": 19,
      "songTitle": "The Less I Know the Better",
      "userId": 3,
      "username": "vinyl_owl",
      "overallRating": 3.5,
      "comment": "Catchy, but overplayed. Other tracks on the album deserve more attention.",
      "createdAt": "2026-11-12T21:17:14.610153Z"
    }
  ],
  "_links": {
    "self": {
      "href": "/api/albums/5/overview",
      "method": "GET"
    },
    "album": {
      "href": "/api/albums/5",
      "method": "GET"
    }
  }
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/albums/999/overview
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Album not found.",
  "status": 404,
  "detail": "Album with id 999 does not exist."
}
```

</details>

#### `POST /api/albums`

Sukuria albumą. Kas gali: administratorius. Atsako kodai: `201`, `400`, `401`, `403`, `422`.

<details><summary>Sėkmingas atvejis → <code>201 Created</code></summary>

```http
POST /api/albums
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 201 Created
Location: /api/albums/6

{
  "id": 6,
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg",
  "songCount": 0,
  "reviewCount": 0,
  "averageRating": null,
  "_links": {
    "self": {
      "href": "/api/albums/6",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
POST /api/albums
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
POST /api/albums
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/albums
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "",
  "artist": "Radiohead",
  "releaseYear": 1800,
  "genre": "Rock",
  "coverUrl": "not a link"
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "title": [
      "The Title field is required."
    ],
    "releaseYear": [
      "The field ReleaseYear must be between 1900 and 2100."
    ],
    "coverUrl": [
      "Cover URL must be an http(s) address or a path starting with '/'."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/albums
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `PUT /api/albums/{albumId}`

Pakeičia visus albumo duomenis. Kas gali: administratorius. Atsako kodai: `200`, `400`, `401`, `403`, `404`, `422`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
PUT /api/albums/6
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Art Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 200 OK

{
  "id": 6,
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Art Rock",
  "coverUrl": "/covers/teal-bloom.jpg",
  "songCount": 0,
  "reviewCount": 0,
  "averageRating": null,
  "_links": {
    "self": {
      "href": "/api/albums/6",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
PUT /api/albums/6
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
PUT /api/albums/6
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
PUT /api/albums/999
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 2007,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Album not found.",
  "status": 404,
  "detail": "Album with id 999 does not exist."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
PUT /api/albums/6
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "In Rainbows",
  "artist": "Radiohead",
  "releaseYear": 1800,
  "genre": "Alternative Rock",
  "coverUrl": "/covers/teal-bloom.jpg"
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "releaseYear": [
      "The field ReleaseYear must be between 1900 and 2100."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
PUT /api/albums/{albumId}
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `DELETE /api/albums/{albumId}`

Ištrina albumą kartu su jo dainomis ir atsiliepimais. Kas gali: administratorius. Atsako kodai: `204`, `401`, `403`, `404`.

<details><summary>Sėkmingas atvejis → <code>204 No Content</code></summary>

```http
DELETE /api/albums/6
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 204 No Content
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
DELETE /api/albums/6
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
DELETE /api/albums/1
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
DELETE /api/albums/999
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Album not found.",
  "status": 404,
  "detail": "Album with id 999 does not exist."
}
```

</details>

### 4.4.3. Dainos

#### `GET /api/albums/{albumId}/songs`

Albumo dainų sąrašas su puslapiavimu ir filtrais. Kas gali: visi. Atsako kodai: `200`, `400`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums/1/songs?pageSize=2&search=a
```

```http
HTTP/1.1 200 OK

{
  "items": [
    {
      "id": 1,
      "albumId": 1,
      "title": "Airbag",
      "trackNumber": 1,
      "durationSeconds": 284,
      "reviewCount": 2,
      "averageRating": 3.875
    }
  ],
  "page": 1,
  "pageSize": 2,
  "totalCount": 3,
  "totalPages": 2,
  "_links": {
    "self": {
      "href": "/api/albums/1/songs?search=a&page=1&pageSize=2",
      "method": "GET"
    },
    "first": {
      "href": "/api/albums/1/songs?search=a&page=1&pageSize=2",
      "method": "GET"
    }
  }
}
```

</details>

<details><summary>Neteisingas puslapiavimas → <code>400 Bad Request</code></summary>

```http
GET /api/albums/1/songs?page=0
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Invalid query parameters.",
  "status": 400,
  "errors": {
    "page": [
      "page must be 1 or greater."
    ]
  }
}
```

</details>

<details><summary>Albumas neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/albums/999/songs
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Album not found.",
  "status": 404,
  "detail": "Album with id 999 does not exist."
}
```

</details>

#### `GET /api/albums/{albumId}/songs/{songId}`

Vienos dainos duomenys. Kas gali: visi. Atsako kodai: `200`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums/1/songs/2
```

```http
HTTP/1.1 200 OK

{
  "id": 2,
  "albumId": 1,
  "title": "Paranoid Android",
  "trackNumber": 2,
  "durationSeconds": 383,
  "reviewCount": 3,
  "averageRating": 4.5,
  "_links": {
    "self": {
      "href": "/api/albums/1/songs/2",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/1/songs/2",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Daina nepriklauso albumui → <code>404 Not Found</code></summary>

```http
GET /api/albums/2/songs/2
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Song not found.",
  "status": 404,
  "detail": "Song with id 2 does not exist."
}
```

</details>

#### `POST /api/albums/{albumId}/songs`

Prideda dainą prie albumo. Kas gali: administratorius. Atsako kodai: `201`, `400`, `401`, `403`, `404`, `422`.

<details><summary>Sėkmingas atvejis → <code>201 Created</code></summary>

```http
POST /api/albums/6/songs
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 201 Created
Location: /api/albums/6/songs/20

{
  "id": 20,
  "albumId": 6,
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255,
  "reviewCount": 0,
  "averageRating": null,
  "_links": {
    "self": {
      "href": "/api/albums/6/songs/20",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6/songs/20",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
POST /api/albums/6/songs
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
POST /api/albums/6/songs
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>Albumas neegzistuoja → <code>404 Not Found</code></summary>

```http
POST /api/albums/999/songs
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Album not found.",
  "status": 404,
  "detail": "Album with id 999 does not exist."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/albums/6/songs
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 0,
  "durationSeconds": 0
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "trackNumber": [
      "The field TrackNumber must be between 1 and 99."
    ],
    "durationSeconds": [
      "The field DurationSeconds must be between 1 and 7200."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/albums/{albumId}/songs
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `PUT /api/albums/{albumId}/songs/{songId}`

Pakeičia visus dainos duomenis. Kas gali: administratorius. Atsako kodai: `200`, `400`, `401`, `403`, `404`, `422`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
PUT /api/albums/6/songs/20
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 256
}
```

```http
HTTP/1.1 200 OK

{
  "id": 20,
  "albumId": 6,
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 256,
  "reviewCount": 0,
  "averageRating": null,
  "_links": {
    "self": {
      "href": "/api/albums/6/songs/20",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6/songs/20",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
PUT /api/albums/6/songs/20
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
PUT /api/albums/6/songs/20
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
PUT /api/albums/6/songs/999
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 255
}
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Song not found.",
  "status": 404,
  "detail": "Song with id 999 does not exist."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
PUT /api/albums/6/songs/20
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "title": "Nude",
  "trackNumber": 3,
  "durationSeconds": 0
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "durationSeconds": [
      "The field DurationSeconds must be between 1 and 7200."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
PUT /api/albums/{albumId}/songs/{songId}
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `DELETE /api/albums/{albumId}/songs/{songId}`

Ištrina dainą kartu su jos atsiliepimais. Kas gali: administratorius. Atsako kodai: `204`, `401`, `403`, `404`.

<details><summary>Sėkmingas atvejis → <code>204 No Content</code></summary>

```http
DELETE /api/albums/6/songs/20
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 204 No Content
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
DELETE /api/albums/6/songs/20
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
DELETE /api/albums/6/songs/20
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
DELETE /api/albums/6/songs/999
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Song not found.",
  "status": 404,
  "detail": "Song with id 999 does not exist."
}
```

</details>

### 4.4.4. Atsiliepimai

#### `GET /api/albums/{albumId}/songs/{songId}/reviews`

Dainos atsiliepimų sąrašas su puslapiavimu ir filtrais. Kas gali: visi. Atsako kodai: `200`, `400`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums/1/songs/2/reviews?pageSize=2&minRating=4
```

```http
HTTP/1.1 200 OK

{
  "items": [
    {
      "id": 5,
      "songId": 2,
      "userId": 5,
      "username": "quietstorm",
      "lyricsRating": 4,
      "melodyRating": 4,
      "moodRating": 3,
      "expressivenessRating": 5,
      "overallRating": 4,
      "comment": "Brilliant but exhausting. Not something I put on in the background.",
      "createdAt": "2026-11-12T21:17:14.610088Z",
      "updatedAt": null
    }
  ],
  "page": 1,
  "pageSize": 2,
  "totalCount": 3,
  "totalPages": 2,
  "_links": {
    "self": {
      "href": "/api/albums/1/songs/2/reviews?minRating=4&page=1&pageSize=2",
      "method": "GET"
    },
    "first": {
      "href": "/api/albums/1/songs/2/reviews?minRating=4&page=1&pageSize=2",
      "method": "GET"
    }
  }
}
```

</details>

<details><summary>Neteisingas filtras → <code>400 Bad Request</code></summary>

```http
GET /api/albums/1/songs/2/reviews?minRating=9
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Invalid query parameters.",
  "status": 400,
  "errors": {
    "rating": [
      "minRating and maxRating must be between 0 and 5."
    ]
  }
}
```

</details>

<details><summary>Daina neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/albums/6/songs/999/reviews
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Song not found.",
  "status": 404,
  "detail": "Song with id 999 does not exist."
}
```

</details>

#### `GET /api/albums/{albumId}/songs/{songId}/reviews/{reviewId}`

Vieno atsiliepimo duomenys. Kas gali: visi. Atsako kodai: `200`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/albums/6/songs/20/reviews/26
```

```http
HTTP/1.1 200 OK

{
  "id": 26,
  "songId": 20,
  "userId": 7,
  "username": "new_listener",
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "overallRating": 4.5,
  "comment": "Warm, slow and beautiful. The guitars sound like water.",
  "createdAt": "2026-11-12T21:17:17.379987Z",
  "updatedAt": null,
  "_links": {
    "self": {
      "href": "/api/albums/6/songs/20/reviews/26",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6/songs/20/reviews/26",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/albums/6/songs/20/reviews/999
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Review not found.",
  "status": 404,
  "detail": "Review with id 999 does not exist."
}
```

</details>

#### `POST /api/albums/{albumId}/songs/{songId}/reviews`

Sukuria atsiliepimą; autorius nustatomas iš žetono, vienai dainai galimas vienas atsiliepimas. Kas gali: prisijungęs naudotojas. Atsako kodai: `201`, `400`, `401`, `404`, `409`, `422`.

<details><summary>Sėkmingas atvejis → <code>201 Created</code></summary>

```http
POST /api/albums/6/songs/20/reviews
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful. The guitars sound like water."
}
```

```http
HTTP/1.1 201 Created
Location: /api/albums/6/songs/20/reviews/26

{
  "id": 26,
  "songId": 20,
  "userId": 7,
  "username": "new_listener",
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "overallRating": 4.5,
  "comment": "Warm, slow and beautiful. The guitars sound like water.",
  "createdAt": "2026-11-12T21:17:17.3799871Z",
  "updatedAt": null,
  "_links": {
    "self": {
      "href": "/api/albums/6/songs/20/reviews/26",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6/songs/20/reviews/26",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
POST /api/albums/6/songs/20/reviews
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful."
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Daina neegzistuoja → <code>404 Not Found</code></summary>

```http
POST /api/albums/6/songs/999/reviews
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful."
}
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Song not found.",
  "status": 404,
  "detail": "Song with id 999 does not exist."
}
```

</details>

<details><summary>Daina jau įvertinta → <code>409 Conflict</code></summary>

```http
POST /api/albums/6/songs/20/reviews
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful. The guitars sound like water."
}
```

```http
HTTP/1.1 409 Conflict

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.10",
  "title": "Review already exists.",
  "status": 409,
  "detail": "You have already reviewed this song. Edit your existing review instead."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/albums/6/songs/20/reviews
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 7,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": ""
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "melodyRating": [
      "The field MelodyRating must be between 0 and 5."
    ],
    "comment": [
      "The Comment field is required."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/albums/{albumId}/songs/{songId}/reviews
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `PUT /api/albums/{albumId}/songs/{songId}/reviews/{reviewId}`

Pakeičia atsiliepimo įvertinimus ir komentarą. Kas gali: autorius arba administratorius. Atsako kodai: `200`, `400`, `401`, `403`, `404`, `422`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
PUT /api/albums/6/songs/20/reviews/26
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 4,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful. The guitars sound like water."
}
```

```http
HTTP/1.1 200 OK

{
  "id": 26,
  "songId": 20,
  "userId": 7,
  "username": "new_listener",
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 4,
  "expressivenessRating": 4,
  "overallRating": 4.25,
  "comment": "Warm, slow and beautiful. The guitars sound like water.",
  "createdAt": "2026-11-12T21:17:17.379987Z",
  "updatedAt": "2026-11-12T21:17:17.4427322Z",
  "_links": {
    "self": {
      "href": "/api/albums/6/songs/20/reviews/26",
      "method": "GET"
    },
    "update": {
      "href": "/api/albums/6/songs/20/reviews/26",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
PUT /api/albums/6/songs/20/reviews/26
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful."
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Kito naudotojo atsiliepimas → <code>403 Forbidden</code></summary>

```http
PUT /api/albums/6/songs/20/reviews/26
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful. The guitars sound like water."
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "You can only edit your own reviews."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
PUT /api/albums/6/songs/20/reviews/999
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 5,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful."
}
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Review not found.",
  "status": 404,
  "detail": "Review with id 999 does not exist."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
PUT /api/albums/6/songs/20/reviews/26
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "lyricsRating": 4,
  "melodyRating": 5,
  "moodRating": 9,
  "expressivenessRating": 4,
  "comment": "Warm, slow and beautiful."
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "moodRating": [
      "The field MoodRating must be between 0 and 5."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
PUT /api/albums/{albumId}/songs/{songId}/reviews/{reviewId}
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `DELETE /api/albums/{albumId}/songs/{songId}/reviews/{reviewId}`

Ištrina atsiliepimą. Kas gali: autorius arba administratorius. Atsako kodai: `204`, `401`, `403`, `404`.

<details><summary>Sėkmingas atvejis → <code>204 No Content</code></summary>

```http
DELETE /api/albums/6/songs/20/reviews/26
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 204 No Content
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
DELETE /api/albums/6/songs/20/reviews/26
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Kito naudotojo atsiliepimas → <code>403 Forbidden</code></summary>

```http
DELETE /api/albums/6/songs/20/reviews/26
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "You can only delete your own reviews."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
DELETE /api/albums/6/songs/20/reviews/26
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Review not found.",
  "status": 404,
  "detail": "Review with id 26 does not exist."
}
```

</details>

### 4.4.5. Naudotojai

#### `GET /api/users`

Naudotojų sąrašas su puslapiavimu ir filtrais. Kas gali: administratorius. Atsako kodai: `200`, `400`, `401`, `403`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/users?pageSize=2&role=User
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 200 OK

{
  "items": [
    {
      "id": 2,
      "username": "mantas",
      "email": "mantas@glazeaudio.test",
      "role": "User",
      "bio": "Listens to everything from Radiohead to Kendrick.",
      "createdAt": "2026-11-12T21:17:14.04918Z",
      "reviewCount": 6
    }
  ],
  "page": 1,
  "pageSize": 2,
  "totalCount": 6,
  "totalPages": 3,
  "_links": {
    "self": {
      "href": "/api/users?role=User&page=1&pageSize=2",
      "method": "GET"
    },
    "first": {
      "href": "/api/users?role=User&page=1&pageSize=2",
      "method": "GET"
    }
  }
}
```

</details>

<details><summary>Neteisingas puslapiavimas → <code>400 Bad Request</code></summary>

```http
GET /api/users?pageSize=500
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Invalid query parameters.",
  "status": 400,
  "errors": {
    "pageSize": [
      "pageSize must be between 1 and 50."
    ]
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
GET /api/users
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
GET /api/users
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

#### `GET /api/users/{userId}`

Viešas naudotojo profilis; el. paštas rodomas tik pačiam naudotojui ir administratoriui. Kas gali: visi. Atsako kodai: `200`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/users/2
```

```http
HTTP/1.1 200 OK

{
  "id": 2,
  "username": "mantas",
  "email": null,
  "role": "User",
  "bio": "Listens to everything from Radiohead to Kendrick.",
  "createdAt": "2026-11-12T21:17:14.04918Z",
  "reviewCount": 6,
  "_links": {
    "self": {
      "href": "/api/users/2",
      "method": "GET"
    },
    "update": {
      "href": "/api/users/2",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/users/999
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "User not found.",
  "status": 404,
  "detail": "User with id 999 does not exist."
}
```

</details>

#### `GET /api/users/{userId}/reviews`

Naudotojo atsiliepimai su dainos ir albumo informacija. Kas gali: visi. Atsako kodai: `200`, `400`, `404`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
GET /api/users/2/reviews?pageSize=2
```

```http
HTTP/1.1 200 OK

{
  "items": [
    {
      "id": 24,
      "albumId": 5,
      "albumTitle": "Currents",
      "albumArtist": "Tame Impala",
      "songId": 19,
      "songTitle": "The Less I Know the Better",
      "overallRating": 4,
      "comment": "That bassline carries everything. The story is silly, which fits the song.",
      "createdAt": "2026-11-12T21:17:14.610153Z",
      "updatedAt": null
    }
  ],
  "page": 1,
  "pageSize": 2,
  "totalCount": 6,
  "totalPages": 3,
  "_links": {
    "self": {
      "href": "/api/users/2/reviews?page=1&pageSize=2",
      "method": "GET"
    },
    "first": {
      "href": "/api/users/2/reviews?page=1&pageSize=2",
      "method": "GET"
    }
  }
}
```

</details>

<details><summary>Neteisingas filtras → <code>400 Bad Request</code></summary>

```http
GET /api/users/2/reviews?minRating=9
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Invalid query parameters.",
  "status": 400,
  "errors": {
    "minRating": [
      "minRating must be between 0 and 5."
    ]
  }
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
GET /api/users/999/reviews
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "User not found.",
  "status": 404,
  "detail": "User with id 999 does not exist."
}
```

</details>

#### `POST /api/users`

Sukuria naudotojo paskyrą. Kas gali: administratorius. Atsako kodai: `201`, `400`, `401`, `403`, `409`, `422`.

<details><summary>Sėkmingas atvejis → <code>201 Created</code></summary>

```http
POST /api/users
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "username": "guest_dj",
  "email": "guest_dj@example.com",
  "password": "Listening123!"
}
```

```http
HTTP/1.1 201 Created
Location: /api/users/8

{
  "id": 8,
  "username": "guest_dj",
  "email": "guest_dj@example.com",
  "role": "User",
  "bio": null,
  "createdAt": "2026-11-12T21:17:17.5370975Z",
  "reviewCount": 0,
  "_links": {
    "self": {
      "href": "/api/users/8",
      "method": "GET"
    },
    "update": {
      "href": "/api/users/8",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
POST /api/users
Content-Type: application/json

{
  "username": "guest_dj",
  "email": "guest_dj@example.com",
  "password": "Listening123!"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Ne administratorius → <code>403 Forbidden</code></summary>

```http
POST /api/users
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "username": "guest_dj",
  "email": "guest_dj@example.com",
  "password": "Listening123!"
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Your role does not allow this action."
}
```

</details>

<details><summary>El. paštas užimtas → <code>409 Conflict</code></summary>

```http
POST /api/users
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "username": "guest_dj2",
  "email": "guest_dj@example.com",
  "password": "Listening123!"
}
```

```http
HTTP/1.1 409 Conflict

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.10",
  "title": "Email already registered.",
  "status": 409,
  "detail": "The email 'guest_dj@example.com' is already in use."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
POST /api/users
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "username": "x",
  "email": "nope",
  "password": "1"
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "username": [
      "The field Username must be a string with a minimum length of 3 and a maximum length of 50."
    ],
    "email": [
      "The Email field is not a valid e-mail address."
    ],
    "password": [
      "The field Password must be a string with a minimum length of 8 and a maximum length of 100."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
POST /api/users
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `PUT /api/users/{userId}`

Pakeičia naudotojo duomenis; rolę keisti gali tik administratorius. Kas gali: pats naudotojas arba administratorius. Atsako kodai: `200`, `400`, `401`, `403`, `404`, `409`, `422`.

<details><summary>Sėkmingas atvejis → <code>200 OK</code></summary>

```http
PUT /api/users/7
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "username": "new_listener",
  "email": "new_listener@example.com",
  "bio": "Jazz and soul."
}
```

```http
HTTP/1.1 200 OK

{
  "id": 7,
  "username": "new_listener",
  "email": "new_listener@example.com",
  "role": "User",
  "bio": "Jazz and soul.",
  "createdAt": "2026-11-12T21:17:16.056779Z",
  "reviewCount": 1,
  "_links": {
    "self": {
      "href": "/api/users/7",
      "method": "GET"
    },
    "update": {
      "href": "/api/users/7",
      "method": "PUT"
    }
  }
}
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
PUT /api/users/2
Content-Type: application/json

{
  "username": "mantas",
  "email": "mantas@glazeaudio.test"
}
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Naudotojas bando pakeisti savo rolę → <code>403 Forbidden</code></summary>

```http
PUT /api/users/7
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "username": "new_listener",
  "email": "new_listener@example.com",
  "role": "Admin"
}
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "Only admins can change roles."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
PUT /api/users/999
Authorization: Bearer <administratoriaus žetonas>
Content-Type: application/json

{
  "username": "someone",
  "email": "someone@example.com"
}
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "User not found.",
  "status": 404,
  "detail": "User with id 999 does not exist."
}
```

</details>

<details><summary>Vardas užimtas → <code>409 Conflict</code></summary>

```http
PUT /api/users/2
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "username": "vinyl_owl",
  "email": "mantas@glazeaudio.test"
}
```

```http
HTTP/1.1 409 Conflict

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.10",
  "title": "Username already taken.",
  "status": 409,
  "detail": "The username 'vinyl_owl' is already in use."
}
```

</details>

<details><summary>Validacijos klaida → <code>422 Unprocessable Entity</code></summary>

```http
PUT /api/users/2
Authorization: Bearer <naudotojo žetonas>
Content-Type: application/json

{
  "username": "mantas",
  "email": "not-an-email"
}
```

```http
HTTP/1.1 422 Unprocessable Entity

{
  "type": "https://tools.ietf.org/html/rfc4918#section-11.2",
  "title": "One or more validation errors occurred.",
  "status": 422,
  "errors": {
    "email": [
      "The Email field is not a valid e-mail address."
    ]
  }
}
```

</details>

<details><summary>Netinkamas JSON → <code>400 Bad Request</code></summary>

```http
PUT /api/users/{userId}
Content-Type: application/json

{bad
```

```http
HTTP/1.1 400 Bad Request

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "The request could not be read.",
  "status": 400
}
```

</details>

#### `DELETE /api/users/{userId}`

Ištrina paskyrą kartu su naudotojo atsiliepimais. Kas gali: pats naudotojas arba administratorius. Atsako kodai: `204`, `401`, `403`, `404`.

<details><summary>Sėkmingas atvejis → <code>204 No Content</code></summary>

```http
DELETE /api/users/8
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 204 No Content
```

</details>

<details><summary>Neprisijungęs → <code>401 Unauthorized</code></summary>

```http
DELETE /api/users/2
```

```http
HTTP/1.1 401 Unauthorized

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.2",
  "title": "Authentication required.",
  "status": 401,
  "detail": "Log in and send the access token as 'Authorization: Bearer <token>'."
}
```

</details>

<details><summary>Kito naudotojo paskyra → <code>403 Forbidden</code></summary>

```http
DELETE /api/users/3
Authorization: Bearer <naudotojo žetonas>
```

```http
HTTP/1.1 403 Forbidden

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden.",
  "status": 403,
  "detail": "You can only delete your own account."
}
```

</details>

<details><summary>Neegzistuoja → <code>404 Not Found</code></summary>

```http
DELETE /api/users/999
Authorization: Bearer <administratoriaus žetonas>
```

```http
HTTP/1.1 404 Not Found

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "User not found.",
  "status": 404,
  "detail": "User with id 999 does not exist."
}
```

</details>


---

← [[3. Naudotojo sąsajos projektas|3 Naudotojo sąsajos projektas]]  ·  [[5. Išvados|5 Išvados]] →
