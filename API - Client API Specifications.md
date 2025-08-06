# `clientAPI` Specifications

This module defines **client-facing API endpoints** under the `/api/client` prefix. These endpoints allow clients to interact with the quiz system: retrieving quiz state and questions, submitting answers, reviewing results, and subscribing to real-time events via WebSocket.

---

## `GET /api/client/getQuizState`

### Description:

Returns the current quiz phase as a string.

### Response:

```json
{
    "phase": "running"
}
```

* `phase`: One of `"idle"`, `"running"`, or `"scoring"`.

### Errors:

* None.

---

## `GET /api/client/getQuestions`

### Description:

Returns the quiz questions (buildings) for the current quiz round, localized by language and filtered by quiz size.

### Query Parameters:

* `lang`: Required. Language code (`"hu"` or `"en"`).
* `size`: Required. Quiz size (`20` or `100`).

**Example:**
`GET /api/client/getQuestions?lang=en&size=20`

### Response:

```json
[
    {"id": 123, "name": "Colosseum", "country": "Italy", "city": "Rome"},
    {"id": 124, "name": "Eiffel Tower", "country": "France", "city": "Paris"},
    ...
]
```

* Each object represents a localized building/question.

### Errors:

* **400 Bad Request**:

  * Missing or invalid `lang`.
  * Missing or invalid `size`.

---

## `POST /api/client/uploadAnswers`

### Description:

Submits a team's answers. If valid, the server stores them and returns a generated `teamID`.

### Request Body:

```json
{
    "name": "Team Rocket",
    "lang": "en",
    "answers": [
        {"id": 101, "answer": 1},
        {"id": 102, "answer": 2},
        ...
    ]
}
```

* `name`: Team name (required).
* `lang`: Language code (`"en"` or `"hu"`) (required).
* `answers`: A list of submitted answers (required).

  * Each item includes:

    * `id`: ID of the building.
    * `answer`: Submitted numeric answer.

### Response:

```json
{
    "teamID": 9876543210
}
```

* `teamID`: Unique numeric team identifier (`5e9 <= teamID < 1e10`).

### Errors:

* **400 Bad Request**:

  * Missing or invalid `"name"`, `"lang"`, or `"answers"`.
  * `answers` is not a list or is improperly formatted.
  * Number of answers does not match quiz size.

* **500 Internal Server Error**:

  * Unexpected failure during database operations.

---

## `GET /api/client/getAnswers`

### Description:

Returns a team's submitted answers, including which were correct, their total score, and submission timestamp.

### Query Parameters:

* `teamID`: Required. Numeric team ID.

**Example:**
`GET /api/client/getAnswers?teamID=9876543210`

### Response:

```json
{
    "score": 15,
    "submittedAt": "2025-07-29T13:45:12.000",
    "quizdata": [
        {"name": "Colosseum", "country": "Italy", "city": "Rome", "answers": 2, "correct": true},
        {"name": "Eiffel Tower", "country": "France", "city": "Paris", "answers": 1, "correct": false},
        ...
    ]
}
```

* `score`: Total number of correct answers.
* `submittedAt`: ISO 8601 formatted timestamp.
* `quizdata`: A list of answered questions.

  * `name`, `country`, `city`: Localized building info.
  * `answers`: Submitted answer.
  * `correct`: Boolean indicating correctness.

### Errors:

* **400 Bad Request**:

  * Missing or invalid `teamID`.

---

## `GET /api/client/events`

### Description:

Upgrades to a **WebSocket** connection for receiving real-time quiz events.

### Behavior:

* Accepts WebSocket connections.
* Adds/removes clients to a global client set.
* Sends structured event messages to clients.

### Event Format:

```json
{
    "event": "quizStarted",
    "timestamp": "2025-07-29T13:50:00.000"
}
```

* `event`: One of:

  * `"quizStarted"` – Indicates quiz start.
  * `"quizEnded"` – Indicates quiz end.
  * `"resultsReady"` – Indicates results are ready.
* `timestamp`: ISO-formatted timestamp relevant to the event.

### Errors:

* Errors during WebSocket operations are logged but not returned to clients.

---

## `GET|POST /api/client/*`

### Description:

Catches all undefined `GET` and `POST` requests under `/api/client`.

### Response:

* **404 Not Found**:

  ```text
  API-Client GET endpoint 'unknown' doesn't exist.
  ```

  or

  ```text
  API-Client POST endpoint 'unknown' doesn't exist.
  ```
