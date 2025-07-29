# Web Server File Handlers Documentation

These HTTP handlers serve static text files from specific directories on disk. The root folders are specified in the `.env` file. They are designed to handle requests for the **Client**, **Search** and **Admin** web interfaces, returning HTML or other text-based files such as CSS or JavaScript.

---

# General info

### Expected Inputs
* None. These endpoints serve static files based solely on the request path.

### Returns
`httpResponse` object with:
* **Content:** Contents of the requested file (as text).
* **Content-Type:** Determined via MIME type guessing (e.g., `text/html`, `text/css`, `application/javascript`, etc.).
* **Encoding:** Automatically inferred, defaults to `"utf-8"`.

### Errors Handled
* `403 Forbidden`:
  * If the path contains `..`
  * If the target is not a file
* `404 Not Found`: If the requested file does not exist
* `500 Internal Server Error`: If an API path (`/api/...`) is accidentally routed here

---

## URLs

### GET `/`
**Description:** Serves static files from the `CLIENT_ROOT` directory for the main Client-facing interface.

**Example Use Case:**
Accessing the root index page:
```http
GET /index.html
```

### GET `/search/`
**Description:** Serves static files from the `SEARCH_ROOT` directory for the Search interface.

**Example Use Case:**
Requesting the Search UI homepage:
```http
GET /search/index.html
```

### GET `/admin/`
**Description:** Serves static files from the `ADMIN_ROOT` directory for the Admin panel.

**Example Use Case:**
Loading the Admin JavaScript logic:

```http
GET /admin/assets/admin.js
```

---

**Security Note:** These handlers explicitly block path traversal attempts and do not allow access to non-file resources.
