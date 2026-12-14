
## HTTP Methods (Short Description)

HTTP methods define what action we want to perform on a server or resource in an API.

| HTTP Method | Description | Example |
| --- | --- | --- |
| GET | Retrieve or read data | View students |
| POST | Create new data | Add a student |
| PUT | Update entire existing data | Update all student information |
| PATCH | Update specific data | Update student name only |
| DELETE | Delete existing data | Delete a student |
| HEAD | Get response headers only, without the response body | Check resource information |
| OPTIONS | Check which HTTP methods a server supports | Check API methods |

## FastAPI Examples

python

```python
# GET - Read
@app.get("/students")
def get_students():
    return {"message": "All students"}

# POST - Create
@app.post("/students")
def create_student():
    return {"message": "Student created"}

# PUT - Full Update
@app.put("/students/{id}")
def update_student(id: int):
    return {"message": "Student fully updated"}

# PATCH - Partial Update
@app.patch("/students/{id}")
def partial_update(id: int):
    return {"message": "Student partially updated"}

# DELETE - Delete
@app.delete("/students/{id}")
def delete_student(id: int):
    return {"message": "Student deleted"}
```

## Easy way to remember

- GET = Read
- POST = Create
- PUT = Full Update
- PATCH = Partial Update
- DELETE = Remove

Example: In a Student Management API, these five methods handle almost all basic CRUD operations.

----
## Path Parameter

A Path Parameter is a variable included directly in the URL to identify a specific resource or data.

Example (FastAPI):

python

```python
@app.get("/students/{id}")
def get_student(id: int):
    return {"student_id": id}
```

URL:

text

```text
http://127.0.0.1:8000/students/100
```

Output:

json

```json
{
    "student_id": 100
}
```

Key points:

- Defined using `{}` in the URL.
- Used to identify specific resources.
- Required by default.
- Can specify data types like `int` and `str`.

In short: Path Parameter = Passing data through the URL path.

---
## FastAPI `Path()` Function

`Path()` is used to add validation, descriptions, examples, and constraints to path parameters in FastAPI.

### Example

python

```python
from fastapi import FastAPI, Path

app = FastAPI()

@app.get("/students/{id}")
def get_student(
    id: int = Path(
        ...,
        description="Student ID",
        ge=1,
        example=100
    )
):
    return {"student_id": id}
```

### Common `Path()` Parameters

| Parameter | Description |
| --- | --- |
| `...` | Makes the parameter required |
| `title` | Parameter title |
| `description` | Parameter description |
| `ge` | Greater than or equal to |
| `gt` | Greater than |
| `le` | Less than or equal to |
| `lt` | Less than |
| `min_length` | Minimum string length |
| `max_length` | Maximum string length |

In short: `Path()` helps validate and document URL path parameters in FastAPI.

---
# HTTP Status Codes – Complete Description

HTTP Status Codes are three-digit numbers returned by a server to indicate the result of an HTTP request.

There are 5 main categories of HTTP status codes.

## 1. 1xx – Informational

The request has been received, and the server is continuing the process.

| Code | Name | Description |
| --- | --- | --- |
| 100 | Continue | Client can continue sending the request. |
| 101 | Switching Protocols | Server agrees to change protocols. |
| 102 | Processing | Server is processing the request. |
| 103 | Early Hints | Server sends preliminary response headers. |

## 2. 2xx – Success

The request was successfully received, understood, and processed.

| Code | Name | Description |
| --- | --- | --- |
| 200 | OK | Request successful. |
| 201 | Created | New resource created successfully. |
| 202 | Accepted | Request accepted for processing. |
| 203 | Non-Authoritative Information | Returned information may come from another source. |
| 204 | No Content | Request successful, but no response body. |
| 205 | Reset Content | Client should reset the document view. |
| 206 | Partial Content | Partial resource returned. |
| 207 | Multi-Status | Multiple status results returned. |
| 208 | Already Reported | Resource already reported. |
| 226 | IM Used | Server returned a modified representation. |

## 3. 3xx – Redirection

The client needs to take additional action to complete the request.

| Code | Name | Description |
| --- | --- | --- |
| 300 | Multiple Choices | Multiple response options available. |
| 301 | Moved Permanently | Resource permanently moved. |
| 302 | Found | Resource temporarily located elsewhere. |
| 303 | See Other | Redirect to another URL using GET. |
| 304 | Not Modified | Resource has not changed. |
| 305 | Use Proxy | Deprecated. |
| 306 | Unused | No longer used. |
| 307 | Temporary Redirect | Temporary redirect; method unchanged. |
| 308 | Permanent Redirect | Permanent redirect; method unchanged. |

## 4. 4xx – Client Error

The request contains an error or cannot be fulfilled because of a client-side issue.

| Code | Name | Description |
| --- | --- | --- |
| 400 | Bad Request | Invalid request. |
| 401 | Unauthorized | Authentication required or failed. |
| 402 | Payment Required | Reserved for future use. |
| 403 | Forbidden | Access denied. |
| 404 | Not Found | Resource not found. |
| 405 | Method Not Allowed | HTTP method not supported for this resource. |
| 406 | Not Acceptable | Server cannot provide an acceptable response format. |
| 407 | Proxy Authentication Required | Proxy authentication required. |
| 408 | Request Timeout | Request took too long. |
| 409 | Conflict | Request conflicts with current resource state. |
| 410 | Gone | Resource permanently removed. |
| 411 | Length Required | Content-Length header required. |
| 412 | Precondition Failed | Request condition not satisfied. |
| 413 | Content Too Large | Request body too large. |
| 414 | URI Too Long | URL is too long. |
| 415 | Unsupported Media Type | Unsupported request format. |
| 416 | Range Not Satisfiable | Requested range unavailable. |
| 417 | Expectation Failed | Server cannot meet request expectation. |
| 418 | I'm a teapot | April Fools' status code. |
| 421 | Misdirected Request | Request sent to the wrong server. |
| 422 | Unprocessable Content | Request data is invalid. |
| 423 | Locked | Resource is locked. |
| 424 | Failed Dependency | Dependent request failed. |
| 425 | Too Early | Server refuses a potentially replayed request. |
| 426 | Upgrade Required | Protocol upgrade required. |
| 428 | Precondition Required | Request must include a condition. |
| 429 | Too Many Requests | Too many requests sent. |
| 431 | Request Header Fields Too Large | Request headers too large. |
| 451 | Unavailable For Legal Reasons | Resource unavailable due to legal restrictions. |

## 5. 5xx – Server Error

The server failed to complete a valid request.

| Code | Name | Description |
| --- | --- | --- |
| 500 | Internal Server Error | Unexpected server error. |
| 501 | Not Implemented | Server does not support the requested functionality. |
| 502 | Bad Gateway | Invalid response from upstream server. |
| 503 | Service Unavailable | Server temporarily unavailable. |
| 504 | Gateway Timeout | Upstream server took too long to respond. |
| 505 | HTTP Version Not Supported | HTTP version not supported. |
| 506 | Variant Also Negotiates | Internal server configuration error. |
| 507 | Insufficient Storage | Server cannot store the required representation. |
| 508 | Loop Detected | Infinite processing loop detected. |
| 510 | Not Extended | Further extensions required. |
| 511 | Network Authentication Required | Network authentication required. |

## Most important status codes for FastAPI

These are the codes you will frequently use when developing CRUD APIs.

| Code | Use case |
| --- | --- |
| 200 | Data retrieved successfully |
| 201 | Student created successfully |
| 204 | Student deleted successfully, no response body |
| 400 | Invalid request |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Student not found |
| 409 | Student ID already exists |
| 422 | Validation error |
| 500 | Internal server error |
| 503 | Service unavailable |

## FastAPI example

python

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()

@app.get("/students/{id}")
def get_student(id: int):

    if id == 100:
        return {
            "id": 100,
            "name": "Md. Atiar"
        }

    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail="Student not found"
    )
```

Remember these five categories:

- 1xx = Informational
- 2xx = Success
- 3xx = Redirection
- 4xx = Client Error
- 5xx = Server Error

Note: These tables cover the commonly registered HTTP status codes, not every possible experimental or unregistered code.

----
