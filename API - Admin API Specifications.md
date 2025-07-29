# `adminAPI.py` Specifications

This module defines **admin-facing API endpoints** under the `/api/admin` prefix. These allow administrators to retrieve building data, quiz results, and individual team submissions. These endpoints are read-only and require no authentication by default.

---

## `GET /api/admin/getAllBuildingsData`

### Description:
Returns a list of all buildings, including answers and localized fields for each supported language.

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

### Errors:
* None explicitly defined. May raise **500 Internal Server Error** on DB failure.

---

## `GET /api/admin/getQuizResults`

### Description:
Returns a leaderboard of all teams in the current quiz round, sorted by score and submission time.

### Response:
```json
{
    "0": {"id": 42, "name": "Team Rocket", "score": 3, "submittedAt": "2025-07-29T14:21:45.000"},
    "1": { ... },
    ...
}
```
* Each entry contains:
  * `id`: Team ID.
  * `name`: Team name.
  * `score`: Number of correct answers.
  * `submittedAt`: ISO timestamp of submission.

### Errors:
* Returns `{}` if no teams have submitted answers yet.

---

## `GET /api/admin/getQuizdata`

### Description:
Returns the answers and correctness of a single team by ID, localized to the team's language.

### Query Parameters:
* `teamID`: ID of the team.

**Example:**
`GET /api/admin/getQuizdata?teamID=9876543210`

### Response:
```json
{
  "0": {"name": "Colosseum", "country": "Italy", "city": "Rome", "number": 2, "correct": true  },
  "1": { ... },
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
* **404 Not Found**: Team with given ID not found in DB.

---

## `GET|POST /api/admin/*`

### Description:
Catches unrecognized `GET` and `POST` endpoints under `/api/admin` and returns:
* **404 Not Found**, with a message like:
  ```
  API-Admin GET endpoint 'xyz' doesn't exist.
  ```
