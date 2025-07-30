# `adminAPI` Specifications

This module defines **admin-facing API endpoints** under the `/api/admin` prefix. These endpoints are used to manage quiz state, retrieve quiz and team data, upload quiz answers manually, and manage print jobs.

---

## `GET /api/admin/getStates`

### Description:

Returns the current quiz phase, current quiz number, and the timestamp for the next quiz.

### Response:

```json
{
    "phase": "running",
    "currentQuizNumber": 5,
    "nextQuizAt": "2025-07-30T15:00:00.000"
}
```

* `phase`: Current quiz state (`"idle"`, `"running"`, or `"scoring"`).
* `currentQuizNumber`: Quiz round number.
* `nextQuizAt`: ISO timestamp of the upcoming quiz.

### Errors:

* None expected.

---

## `GET /api/admin/getAllBuildingsData`

### Description:

Returns data for all buildings in the database, including their coordinates, correct answers, and all localized fields.

### Response:

```json
{
    "0": {"id": 2000, "box": 1000, "answer": 68, "name_*": "Colosseum", "country_*": "Italy", "city_*": "Rome", ... },
    "1": { ... },
    ...
}
```
* Each entry includes:
  * *key*: Question index.
  * `id`: ID of the building, `2000 <= id <= 9999`.
  * `box`: ID of the box the building is transported in.
  * `answer`: Correct answer index.
  * `name_*`: Localized name fields for each supported language.
  * `country_*`: Localized country fields for each supported language.
  * `city_*`: Localized city fields for each supported language.
    `*` is the localisation language code

### Errors:

* None expected.

---

## `GET /api/admin/getQuizResults`

### Description:

Returns the leaderboard of all teams from the current quiz round, sorted by score descending then submittedAt ascending.

### Response:

```json
{
    "0": {"id": 42, "name": "Team Rocket", "score": 3, "submittedAt": "2025-07-29T14:21:45.000"},
    "1": { ... },
    ...
}
```

### Errors:

* None expected.

---

## `GET /api/admin/getQuizdata`

### Description:

Returns the quiz submission data for a specific team.

### Query Parameters:

* `teamID`: ID of the team to retrieve data for.

**Example:**
`GET /api/admin/getQuizdata?teamID=9876543210`

### Response:

```json
{
    "0": {
        "name": "Colosseum",
        "country": "Italy",
        "city": "Rome",
        "number": 4,
        "correct": true
    },
    ...
}
```

* Each entry contains:
  * *key*: Question index.
  * `id`: ID of the building, `2000 <= id <= 9999`.
  * `name`: Localized name of the building.
  * `country`: Localized country.
  * `city`: Localized city.
  * `number`: Submitted answer.
  * `correct`: Boolean indicating whether the answer was correct.

### Errors:

* **400 Bad Request**: Missing `teamID` parameter.
* **404 Not Found**: No team found for the given ID.

---

## `POST /api/admin/uploadQuiz`

### Description:

Allows an admin to submit answers for a quiz manually (same structure as client upload but used for paper results).

### Request Body:

```json
{
    "id": "admin-team-id",
    "name": "Team Paper",
    "lang": "en",
    "answers": {
        "0": { "building_id": 1, "answer": 2 },
        ...
    }
}
```

* `id`: Arbitrary identifier (used for naming/logging).
* `name`: Team name.
* `lang`: Language code.
* `answers`: Map of answers per question index.

### Response:

```json
{
  "teamID": 9876543211
}
```

### Errors:

* **400 Bad Request**:
  * Missing fields: `"id"`, `"name"`, `"lang"`, or `"answers"`.
  * Invalid language or incorrect number of answers.

* **500 Internal Server Error**: Any DB failure during insert.

---

## `POST /api/admin/queuePrintjob`

### Description:

Queues a print job for paper quizzes.

### Request Body:

```json
{
    "numberOfTests": "5",
    "language": "en",
    "size": 20
}
```

* `numberOfTests`: How many copies to generate (string of an integer).
* `language`: Language code for the quiz.
* `size`: Quiz size.

### Response:

* **200 OK**: Job accepted and queued.

### Errors:

* **400 Bad Request**:

  * Missing or non-numeric `numberOfTests`.
  * Invalid `language` or `size`.

---

## `GET|POST /api/admin/*`

### Description:

Catches all unrecognized `GET` and `POST` endpoints under `/api/admin`.

### Response:

* **404 Not Found**, with a message like:

  ```
  API GET endpoint 'xyz' doesn't exist.
  ```
