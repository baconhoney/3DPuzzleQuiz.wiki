# `adminAPI` Specifications

This module defines **admin-facing API endpoints** under the `/api/admin` prefix. These endpoints allow administrators to manage quiz state, retrieve building and team data, submit answers manually (e.g., from paper quizzes), and queue print jobs.

---

## `GET /api/admin/getStates`

### Description:

Returns the current quiz state, quiz number, and the timestamp of the next quiz.

### Response:

```json
{
    "phase": "running",
    "currentQuizNumber": 5,
    "nextQuizAt": "2025-07-30T15:00:00.000"
}
```

* `phase`: Quiz phase (`"idle"`, `"running"`, or `"scoring"`).
* `currentQuizNumber`: Current quiz round number.
* `nextQuizAt`: ISO-formatted string representing the next quiz time.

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
        "id": 2000,
        "box": 1000,
        "answer": 68,
        "name_en": "Colosseum",
        "country_en": "Italy",
        "city_en": "Rome",
        "name_hu": "Colosseum",
        "country_hu": "Olaszország",
        "city_hu": "Róma"
    },
    ...
]
```

* Each object contains:

  * `id`: Unique building ID.
  * `box`: Physical box/container ID.
  * `answer`: Correct numeric answer.
  * `name_*`, `country_*`, `city_*`: Localized fields (`*` is the language code like `en`, `hu`).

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
        "id": 42,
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
    "submittedAt": "2025-07-29T13:45:12.000",
    "quizdata": [
        {
            "name": "Colosseum",
            "country": "Italy",
            "city": "Rome",
            "answers": 4,
            "correct": true
        },
        ...
    ]
}
```

* `score`: Number of correct answers.
* `submittedAt`: ISO timestamp of submission.
* `quizdata`: A list of answer objects submitted by the team.

  * `name`, `country`, `city`: Localized building details.
  * `answers`: Submitted answer.
  * `correct`: Boolean indicating correctness.

### Errors:

* **400 Bad Request**: Missing or invalid `teamID`.
* **404 Not Found**: Team not found for the given ID.

---

## `POST /api/admin/uploadQuiz`

### Description:

Submits a manually collected quiz on behalf of a team.

### Request Body:

```json
{
    "teamID": 1234567890,
    "name": "Team Paper",
    "lang": "en",
    "answers": [
        { "id": 1, "answer": 2 },
        { "id": 2, "answer": 3 },
        ...
    ]
}
```

* `teamID`: Numeric ID for the team (should be pre-created).
* `name`: Team name.
* `lang`: Language code.
* `answers`: A list of answer objects.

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

Queues a print job to generate paper quiz sheets.

### Request Body:

```json
{
    "numberOfTests": 5,
    "language": "en",
    "size": 20
}
```

* `numberOfTests`: The number of sheets to generate and print.
* `language`: Language code (`"en"` or `"hu"`).
* `size`: Quiz size (`20` or `100`).

### Response:

* **200 OK**: Print job accepted and processed.

### Errors:

* **400 Bad Request**:

  * Missing or non-numeric `numberOfTests`.
  * Invalid or unsupported `language` or `size`.

---

## `GET|POST /api/admin/*`

### Description:

Handles all unknown `GET` and `POST` requests under `/api/admin`.

### Response:

* **404 Not Found**:

  ```
  API GET endpoint 'xyz' doesn't exist.
  ```

  or

  ```
  API POST endpoint 'xyz' doesn't exist.
  ```
