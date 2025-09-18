# Client API Specification

Base URL: `/api/client`

---

## **GET /getQuizPhase**

**Response JSON**

```json
{
  "phase": "<string>" // Current quiz phase
}
```

---

## **GET /getQuestions**

**Query Parameters**

* `lang`: quiz language (string, required)
* `size`: quiz size (int, required)

**Response JSON**

```json
{
  "questions": [
    {
      "id": <int>,           // Building ID
      "name": "<string>",    // Building name in chosen language
      "location": "<string>" // Location in chosen language
    },
    ...
  ]
}
```

**Errors**

* 400 if `lang` or `size` invalid

---

## **POST /uploadAnswers**

**Request JSON**

```json
{
  "name": "<string>",          // Team name (required)
  "lang": "<string>",          // Quiz language (required)
  "answers": [
    {
      "id": <int>,             // Building ID
      "answer": "<string|int>" // Answer
    },
    ...
  ]
}
```

**Response JSON**

```json
{
  "teamID": <int>,       // Generated team ID
  "codeword": "<string>" // Generated team codeword
}
```

**Errors**

* 400 if required fields missing or invalid

---

## **GET /getAnswers**

**Query Parameters**

* `teamID`: team identifier (int, required)

**Response JSON**

```json
{
  "answers": {
    "score": <int>,             // Team score
    "submittedAt": "<string>",  // ISO timestamp
    "quizdata": [
      {
        "name": "<string>",     // Building name
        "location": "<string>", // Location
        "answer": "<string>",   // Team’s answer
        "correct": <bool>       // Whether correct
      },
      ...
    ]
  }
}
```

**Errors**

* 400 if `teamID` invalid or not found

---

## **GET /getPDF**

**Query Parameters**

* `teamID`: team identifier (int, required)

**Response FileBlob**
- the PDF file

**Errors**

* 400 if `teamID` invalid or not found

---

## **GET /events** (WebSocket)

* Establishes a persistent WebSocket connection for client events.
* Messages are JSON objects:

### Incoming message format:

```json
{
  "event": "<string>", // Event type
  "data": { ... }      // Event payload
}
```

### Notes:

* Messages missing `event` or `data` are ignored.

---

## **404 Handlers**

Any undefined `GET` or `POST` to `/api/client/{fn}` returns:

```json
{
  "error": "API-Client GET/POST endpoint '{fn}' doesn't exist."
}
```