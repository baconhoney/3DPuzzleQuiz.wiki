# `clientAPI` Specifications

This module defines **client-facing API endpoints** under the `/api/client` prefix. These endpoints allow clients to interact with the quiz system: retrieving quiz state and questions, submitting answers, reviewing results, and subscribing to real-time events via WebSocket.

`POST` requests and all `200: OK` responses are stringified JSON objects.

---

## `GET /api/client/getQuizPhase`

### Description:
Returns the current quiz phase as a string.

### Response:
```json
{
    "phase": "running",
    "nextPhaseChangeAt": "2025-08-01T12:00:00.000"
}
```

* `phase`: One of `"idle"`, `"running"`, or `"scoring"`.
* `nextPhaseChangeAt`: The expected time of the next phase-change.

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
{
    "nextPhaseChangeAt": "2025-08-01T12:00:00.000",
    "questions": [
        {"id": 6558, "name": "Smolny Convent", "location": "Saint Petersburg, Russia"},
        {"id": 2795, "name": "St. Patrick cathedral", "location": "New York, United States of America"},
        ...
    ]
}
```

* `nextPhaseChangeAt`: The expected time of the next phase-change.
* `questions`: List of the questions. Each entry is a question:
  * `id`: ID of the building (for returning with the answer).
  * `name`: Localised name of the building.
  * `location`: Localised location of the building.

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
        {"id": 6558, "answer": 34},
        {"id": 2795, "answer": 72},
        ...
    ]
}
```

* `name`: Team name.
* `lang`: Language code (`"en"` or `"hu"`).
* `answers`: A list of submitted answers. Each item includes:
  * `id`: ID of the building.
  * `answer`: Submitted numeric answer.

### Response:
```json
{
    "teamID": 9876543210,
    "nextPhaseChangeAt": "2025-08-01T12:00:00.000"
}
```

* `teamID`: Unique numeric team identifier (`5e9 <= teamID < 1e10`).
* `nextPhaseChangeAt`: The expected time of the next phase-change.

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
    "nextPhaseChangeAt": "2025-08-01T12:00:00.000",
    "answers": {
        "score": 15,
        "submittedAt": "2025-08-01T12:00:00.000",
        "quizdata": [
            {
                "id": 6558,
                "name": "Smolny Convent",
                "location": "Saint Petersburg, Russia",
                "answer": 34,
                "correct": true
            },
            ...
        ]
    }
}
```
* `nextPhaseChangeAt`: The expected time of the next phase-change.
* `answers`: The answers requested.
  * `score`: Total number of correct answers.
  * `submittedAt`: ISO 8601 formatted timestamp.
  * `quizdata`: A list of answered questions.
    * `name`: Localised name of the building.
    * `location`: Localised location of the building.
    * `answers`: Submitted answer.
    * `correct`: Boolean indicating if the answer was correct.

### Errors:
* **400 Bad Request**:
  * Missing or invalid `teamID`.

---

## `ws /api/client/events`

### Description:
Path to a **WebSocket** connection for receiving real-time quiz events.

### Behavior:
* Accepts WebSocket connections.
* Sends structured event messages to clients.

### Event Format:
```json
{
    "event": "quizStarted",
    "nextPhaseChangeAt": "2025-07-29T13:50:00.000"
}
```

* `event`: One of `"quizStarted"`, `"quizEnded"` or `"resultsReady"`
* `nextPhaseChangeAt`: ISO-formatted timestamp relevant to the event.

|      Event      |               NextPhaseChangeAt              | Internal phase |
| :-------------: | -------------------------------------------- | :------------: |
|`"quizStarted"`  | Expected time of the answering phase ending. | `"running"`    |
|`"quizEnded"`    | Expected time of results getting published.  | `"scoring"`    |
|`"resultsReady"` | Expected start of the next quiz game.        | `"idle"`       |

### Errors:
* Errors during WebSocket operations are logged but not returned to clients.

---

## `GET|POST /api/client/*`

### Description:
Catches all undefined `GET` and `POST` requests under `/api/client`.

### Response:
* **404 Not Found**:
  ```text
  API-Client <request type> endpoint '<request url>' doesn't exist.
  ```
