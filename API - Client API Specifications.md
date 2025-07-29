# `clientAPI.py` Specifications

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
Returns the set of questions (buildings) for the current quiz round, localized to the requested language.

### Query Parameters:
* `lang`: Required. Language code (one of `"hu"` or `"en"`).

**Example:**
`GET /api/client/getQuestions?lang=en`

### Response:
```json
{
    "0": {"id": 2000, "name": "Colosseum", "country": "Italy", "city": "Rome"},
    "1": { ... },
    ...
}
```

* *key*: Question index.
* `id`: ID of the building, `2000 <= id <= 9999`.
* `name`: Localized name of the building.
* `country`: Localized country.
* `city`: Localized city.

### Errors:
* **400 Bad Request**:
  * Missing `lang` parameter.
  * Unsupported language code.

---

## `POST /api/client/uploadAnswers`

### Description:
Uploads a team's answers to the database and calculates their score.

### Request Body:
```json
{
    "name": "Team Rocket",
    "lang": "en",
    "answers": {
        "0": {"id": 1, "answer": 2},
        "1": { ... },
        ...
    }
}
```
* `name`: Team name (required).
* `lang`: Language code (must be supported).
* `answers`: Object, mapping question indices to submitted answers:
  * *key*: Question index.
  * `id`: the building's ID.
  * `answer`: the number entered for that building.

### Response:
```json
{
  "teamID": 9876543210
}
```
* `teamID`: Unique identifier for the submitted team, `5e9 <= teamID <= 1e10-1`.

### Errors:
* **400 Bad Request**:
  * Missing fields: `"name"`, `"lang"`, or `"answers"`.
  * Invalid or unsupported language code.
* **500 Internal Server Error**:
  * Any unexpected failure during DB operations.

---

## `GET /api/client/getAnswers`

### Description:
Returns the submitted answers and final score for a team by ID.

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
  * `correct`: Whether the answer was correct.
* `score`: Number of correct answers.
* `submittedAt`: ISO-formatted timestamp.

### Errors:
* **400 Bad Request**: Missing `teamID` parameter.
* **404 Not Found**: No team with the given ID.

---

## `GET /api/client/events`

### Description:
Establishes a **WebSocket** connection for real-time updates/events during the quiz.

### Behavior:
* Accepts a WebSocket handshake.
* Tracks client connection/disconnection.
* Sends `events` as json:
  ```json
  {
      "event": <"quizStarted" | "quizEnded" | "resultsReady">,
      "timestamp": "<YYYY-MM-DDTHH:MM:SS.sss>"
  }
  ```
  where `timestamp` means (event `->` meaning):
  - quizStarted `->` quiz ending time
  - quizEnded `->` expected results-ready time
  - resultsReady `->` next quiz start time

### Errors:
* **WebSocket connection error**: Logged if something goes wrong during interaction.

---

## `GET|POST /api/client/*`

### Description:
Catches unrecognized `GET` and `POST` endpoints under `/api/client` and returns:
* **404 Not Found**, with a message like:
  ```
  API-Client GET endpoint 'xyz' doesn't exist.
  ```
