# `adminAPI` Specifications

This module defines **admin-facing API endpoints** under the `/api/admin` prefix. These endpoints allow administrators to manage quiz state, retrieve building and team data, submit answers manually (e.g., from paper quizzes), and queue print jobs.

`POST` requests and all `200: OK` responses are stringified JSON objects.

---

## `GET /api/admin/getStates`

### Description:
Returns the current quiz state, quiz number, and the timestamp of the next quiz.

### Response:
```json
{
    "phase": "running",
    "currentQuizNumber": 5,
    "nextPhaseChangeAt": "2025-07-30T15:00:00.000"
}
```

* `phase`: Quiz phase (`"idle"`, `"running"`, or `"scoring"`).
* `currentQuizNumber`: Current quiz round number.
* `nextPhaseChangeAt`: ISO-formatted string representing the next quiz time.

### Errors:
* None.

---

## `GET /api/admin/getAllBuildingsData`

### Description:
Returns a list of all buildings in the database, including their location, correct answers, and all localized names.

### Response:
```json
[
    {
        "id": 2762,
        "box": 1320,
        "answer": 32,
        "type": "hajó",
        "name_hu": "Sky Tower",
        "location_hu": "Új-Zéland, Auckland",
        "name_en": "Sky tower",
        "location_en": "Auckland, New-Zealand"
    },
    ...
]
```

* Each object contains:
  * `id`: Unique building ID.
  * `box`: Physical box ID if exists (can be `null`).
  * `answer`: Correct numeric answer (if building is in use, `null` otherwise).
  * `type`: The type of the building in hungarian.
  * `name_*`, `location_*`: Localized fields (`*` is the language code like `en`, `hu`).

### Errors:
* None.

---

## `GET /api/admin/getQuizResults`

### Description:
Returns the leaderboard for the current quiz round, sorted by score (descending) and submission time (ascending).

### Response:
```json
[
    {
        "id": 1234567890,
        "name": "Team Rocket",
        "language": "en",
        "quizSize": 20,
        "score": 3,
        "submittedAt": "2025-07-29T14:21:45.000"
    },
    ...
]
```

* Each object represents one team's result.

### Errors:
* None.

---

## `GET /api/admin/getQuizdata`

### Description:
Returns the full quiz submission data for a given team.

### Query Parameters:
* `teamID`: Required. Numeric team identifier.

**Example:**
`GET /api/admin/getQuizdata?teamID=9876543210`

### Response:

```json
{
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
```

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

## `POST /api/admin/uploadQuiz`

### Description:
Submits a manually collected quiz on behalf of a team.

### Request Body:
```json
{
    "teamID": 1234567890,
    "name": "Team Rocket",
    "answers": [
        {"id": 6558, "answer": 34},
        {"id": 2795, "answer": 72},
        ...
    ]
}
```

* `teamID`: Team's numeric ID.
* `name`: Team name.
* `answers`: A list of submitted answers. Each item includes:
  * `id`: ID of the building.
  * `answer`: Submitted numeric answer.

### Response:
* **200 OK**: Quiz submitted successfully.

### Errors:
* **400 Bad Request**:
  * Missing or invalid fields: `teamID`, `name`, `lang`, or `answers`.
  * Invalid language or answer list format.

* **500 Internal Server Error**:
  * Database failure during update or insert.

---

## `POST /api/admin/queuePrintjob`

### Description:
Queues a print job to generate paper quiz sheets in the specified language and size.

### Request Body:
```json
{
    "copyCount": 5,
    "language": "en",
    "quizSize": 20
}
```

* `copyCount`: Number of copies to generate (must be a positive integer).
* `language`: Language code (`"en"` or `"hu"`).
* `quizSize`: Quiz size (`20` or `100`).

### Response:
* **200 OK**: Print job successfully queued.

### Errors:
* **400 Bad Request**:
  * `copyCount` is missing, not an integer or smaller than 1.
  * `language` is invalid or missing.
  * `quizSize` is invalid or missing.

---

## `POST /api/admin/nextPhase`

### Description:
Manually transitions the quiz to the next phase, scheduled to change at the provided timestamp.

### Request Body:
```json
{
    "currentPhase": "running",
    "nextPhase": "scoring",
    "nextPhaseChangeAt": "2025-07-30T15:30:00.000"
}
```

* `currentPhase`: The current phase as known by the client (`"idle"`, `"running"`, `"scoring"`).
* `nextPhase`: The expected next phase.
* `nextPhaseChangeAt`: ISO timestamp for when the next phase-change after this is one is expected to happen.

### Response:
* **200 OK**: Phase updated successfully.

### Errors:
* **400 Bad Request**:
  * `currentPhase` or `nextPhase` is missing or invalid.
  * `nextPhaseChangeAt` is missing or not a valid ISO timestamp.
  * `currentPhase` does not match the actual server-side phase.
  * `nextPhase` is not the correct next phase based on the current phase.

---

## `POST /api/admin/setNextPhaseChangeAt`

### Description:
Manually sets the `nextPhaseChangeAt` timestamp for when the next phase should be expected, without changing the current phase.

### Request Body:
```json
{
    "nextPhaseChangeAt": "2025-07-30T15:30:00.000"
}
```

* `nextPhaseChangeAt`: ISO-formatted timestamp for the next scheduled phase change.

### Response:
* **200 OK**: Timestamp updated.

### Errors:
* **400 Bad Request**:
  * `nextPhaseChangeAt` is missing or invalid.

---

## `GET|POST /api/admin/*`

### Description:
Handles all unknown `GET` and `POST` requests under `/api/admin`.

### Response:
* **404 Not Found**:
  ```text
  API-Admin <request type> endpoint '<request url>' doesn't exist.
  ```
