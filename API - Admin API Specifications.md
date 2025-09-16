# Admin API Specification

Base URL: `/api/admin`

---

## **GET /getStates**

**Response JSON**

```json
{
  "phase": "<string>",              // Current quiz phase
  "currentQuizRound": <int>,        // Current round number
  "nextPhaseChangeAt": "<string>"   // ISO timestamp of next phase change
}
```

---

## **GET /getAllBuildingsData**

**Response JSON**

```json
[
  {
    "id": <int>,
    "box": "<string>",
    "answer": "<string>",
    "type": "<string>",
    "name_<lang>": "<string>",
    "location_<lang>": "<string>",
    ...
  },
  ...
]
```

---

## **GET /getLeaderboard**

**Query Parameters**

* `size`: quiz size (optional, string)
* `round`: quiz round (optional, int)

**Response JSON**

```json
[
  {
    "teamID": <int>,
    "teamname": "<string|null>",
    "codeword": "<string|null>",
    "language": "<string>",
    "size": <int>,
    "score": <int|null>,
    "submittedAt": "<string|null>"
  },
  ...
]
```

**Errors**

* 400 if parameters invalid

---

## **GET /getQuizDetails**

**Query Parameters**

* `teamID`: team identifier (int, required)

**Response JSON**

```json
{
  "teamname": "<string|null>",
  "codeword": "<string|null>",
  "language": "<string>",
  "score": <int|null>,
  "submittedAt": "<string|null>",
  "questions": [
    {
      "id": <int>,
      "name": "<string>",
      "location": "<string>",
      "answer": "<string|null>",
      "correct": <bool|null>
    },
    ...
  ]
}
```

**Errors**

* 400 if `teamID` invalid or not found

---

## **POST /uploadQuiz**

**Request JSON**

```json
{
  "teamID": <int>,                // Team ID
  "name": "<string>",             // Team name
  "answers": [
    {
      "id": <int>,                // Building ID
      "answer": "<int>"    // Given answer
    },
    ...
  ]
}
```

**Response**

* `200 OK` on success
* `400 Bad Request` if parameters invalid

---

## **POST /nextPhase**

**Request JSON**

```json
{
  "nextPhase": "<string>",           // Expected next phase
  "nextPhaseChangeAt": "<string>"    // ISO timestamp, must be later than current
}
```

**Response**

* `200 OK` on success
* `400 Bad Request` if phase or timestamp invalid

---

## **POST /setNextPhaseChangeAt**

**Request JSON**

```json
{
  "nextPhaseChangeAt": "<string>" // ISO timestamp, must be later than current
}
```

**Response**

* `200 OK` on success
* `400 Bad Request` if timestamp invalid

---

## **POST /setQuizRound**

**Request JSON**

```json
{
  "newQuizRound": "<int>" // Between 1 and 99
}
```

**Response**

* `200 OK` on success
* `400 Bad Request` if invalid round

---

## **POST /queuePrint**

**Request JSON (digital quiz printout)**

```json
{
  "teamID": <int>
}
```

**Request JSON (paper quizzes)**

```json
{
  "copyCount": <int>,      // > 0
  "language": "<string>",  // Must be valid quiz language
  "quizSize": <int>        // Must be valid quiz size
}
```

**Response**

* `200 OK` on success

---

## **GET /events** (WebSocket)

Persistent WebSocket connection for **admin events**.

**Incoming message format**

```json
{
  "event": "<string>", // Event type
  "data": { ... }      // Event payload
}
```

Notes:

* Messages missing `event` or `data` are ignored.
* Event handlers are in `wsUtils._adminMsgEventListeners`.

---

## **404 Handlers**

Any undefined `GET` or `POST` to `/api/admin/{fn}` returns:

```json
{
  "error": "API GET/POST endpoint '{fn}' doesn't exist."
}
```