# `clientAPI` Specifications

This module defines **client-facing API endpoints** under the `/api/client` prefix. These endpoints serve quiz state and questions, allow clients to submit and retrieve answers, and handle websocket connections.

---

## `GET /api/client/getQuizState`

### Description:

Returns the current quiz state (phase).

### Response:

```json
{
    "state": "running"
}
```

* `state`: Current quiz state as a string (one of `"idle"`, `"running"`, or `"scoring"`).

### Errors:

* None expected.

---

## `GET /api/client/getQuestions`

### Description:

Returns the set of questions (buildings) for the current quiz round, localized to the requested language and filtered by quiz size.

### Query Parameters:

* `lang`: Required. Language code (one of `"hu"` or `"en"`).
* `size`: Required. Quiz size (one of `20` or `100`).

**Example:**
`GET /api/client/getQuestions?lang=en&size=20`

### Response:

```json
{
    "0": {"id": 2000, "name": "Colosseum", "country": "Italy", "city": "Rome"},
    "1": { ... },
    ...
}
```

* *key*: Question index.
* `id`: ID of the building.
* `name`: Localized name of the building.
* `country`: Localized country.
* `city`: Localized city.

### Errors:

* **400 Bad Request**:

  * Missing `lang` or `size` parameter.
  * Unsupported language or quiz size.

---

## `POST /api/client/uploadAnswers`

### Description:

Uploads a team's answers to the database, evaluates them, and returns the generated team ID.

### Request Body:

```json
{
    "name": "Team Rocket",
    "lang": "en",
    "answers": {
        "0": {"building_id": 1, "answer": 2},
        "1": { ... },
        ...
    }
}
```

* `name`: Team name (required).
* `lang`: Language code (must be supported).
* `answers`: Object mapping question indices to answers:
  * *key*: Question index.
  * `building_id`: ID of the building answered.
  * `answer`: Submitted answer number.

### Response:

```json
{
  "teamID": 9876543210
}
```

* `teamID`: Unique identifier for the submitted team, `5e9 <= teamID <= 1e10-1`.

### Errors:

* **400 Bad Request**:
  * Missing required fields: `"name"`, `"lang"`, or `"answers"`.
  * Unsupported language code.
  * Invalid number of answers.

* **500 Internal Server Error**:
  * Unexpected failure during database operations.

---

## `GET /api/client/getAnswers`

### Description:

Returns the submitted answers and score for a team identified by their `teamID`.

### Query Parameters:

* `teamID`: Required. ID of the team to look up.

**Example:**
`GET /api/client/getAnswers?teamID=9876543210`

### Response:

```json
{
    "quizdata": {
        "0": {"name": "Colosseum", "country": "Italy", "city": "Rome", "answers": 2, "correct": true},
        "1": { ... },
        ...
    },
    "score": 15,
    "submittedAt": "2025-07-29T13:45:12.000"
}
```

* `quizdata`: Mapping of answered questions.
  * *key*: Question index.
  * `name`: Localized name of the building.
  * `country`: Localized country.
  * `city`: Localized city.
  * `answers`: Submitted answer value.
  * `correct`: Boolean indicating correctness.

* `score`: Total number of correct answers.
* `submittedAt`: ISO-formatted timestamp of submission.

### Errors:

* **400 Bad Request**: Missing `teamID` parameter.
* **404 Not Found**: No team found for the given ID.

---

## `GET /api/client/events`

### Description:

Establishes a **WebSocket** connection for real-time quiz event notifications.

### Behavior:

* Accepts a WebSocket handshake.
* Tracks connection and disconnection.
* Sends `events` in the following format:

  ```json
  {
      "event": "quizStarted",
      "timestamp": "2025-07-29T13:50:00.000"
  }
  ```

  Where `event` is one of:

  * `"quizStarted"` → Timestamp is the quiz ending time.
  * `"quizEnded"` → Timestamp is the expected results-ready time.
  * `"resultsReady"` → Timestamp is the next quiz start time.

### Errors:

* **WebSocket connection error**: Logged internally.

---

## `GET|POST /api/client/*`

### Description:

Catches unrecognized `GET` and `POST` endpoints under `/api/client` and returns:

* **404 Not Found**, with a message like:

  ```
  API-Client GET endpoint 'unknown' doesn't exist.
  ```
