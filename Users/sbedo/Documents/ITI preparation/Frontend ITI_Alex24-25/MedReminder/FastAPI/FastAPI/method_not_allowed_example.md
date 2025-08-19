# HTTP Method Not Allowed Response Examples

When you use a not allowed HTTP method in your FastAPI application, here's what you get:

## 1. HTTP Status Code

**405 Method Not Allowed**

## 2. Response Format

### Example 1: PATCH on /doctors endpoint

```bash
curl -X PATCH http://localhost:8000/doctors
```

**Response:**

```json
{
  "detail": "Method Not Allowed"
}
```

**Headers:**

```
HTTP/1.1 405 Method Not Allowed
content-type: application/json
content-length: 31
```

### Example 2: HEAD on /patients endpoint

```bash
curl -X HEAD http://localhost:8000/patients
```

**Response:**

```json
{
  "detail": "Method Not Allowed"
}
```

### Example 3: POST on specific doctor endpoint

```bash
curl -X POST http://localhost:8000/doctors/EGP12Hop676
```

**Response:**

```json
{
  "detail": "Method Not Allowed"
}
```

## 3. Allowed Methods for Your Endpoints

| Endpoint                          | Allowed Methods        | Not Allowed Methods               |
| --------------------------------- | ---------------------- | --------------------------------- |
| `/doctors`                        | GET, POST              | PATCH, PUT, DELETE, HEAD, OPTIONS |
| `/doctors/{doctor_code}`          | GET, PUT, DELETE       | POST, PATCH, HEAD, OPTIONS        |
| `/patients`                       | GET, POST              | PATCH, PUT, DELETE, HEAD, OPTIONS |
| `/patients/{patient_email}`       | GET, PUT, DELETE       | POST, PATCH, HEAD, OPTIONS        |
| `/patients/phone/{patient_phone}` | GET, POST, PUT, DELETE | PATCH, HEAD, OPTIONS              |

## 4. Testing with Different Tools

### Using curl:

```bash
curl -X PATCH http://localhost:8000/doctors -v
```

### Using Python requests:

```python
import requests
response = requests.patch('http://localhost:8000/doctors')
print(f"Status: {response.status_code}")
print(f"Response: {response.json()}")
```

### Using JavaScript fetch:

```javascript
fetch("http://localhost:8000/doctors", {
  method: "PATCH",
})
  .then((response) => response.json())
  .then((data) => console.log(data));
```

## 5. Why This Happens

FastAPI automatically handles HTTP method validation. When you define an endpoint like:

```python
@app.get("/doctors")
async def get_doctors():
    return doctors
```

FastAPI only allows GET requests to this endpoint. Any other HTTP method will return a 405 Method Not Allowed response.

## 6. How to Fix

To allow additional methods, you need to add the corresponding decorators:

```python
@app.get("/doctors")
@app.post("/doctors")
@app.put("/doctors")
@app.delete("/doctors")
async def doctors_endpoint():
    # Handle different methods
    pass
```

Or use the `@app.api_route()` decorator:

```python
@app.api_route("/doctors", methods=["GET", "POST", "PUT", "DELETE"])
async def doctors_endpoint():
    # Handle all methods
    pass
```
