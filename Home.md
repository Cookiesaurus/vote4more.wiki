### Vote4More Documentation Homepage

## Generic Error Responses
The following are generic error responses called by several functions throughout the application:
### Default Success Res
```json
{
  "status": 200,
  "message": "ok"
}
```

### Default Not Found Res
```json
{
  "status": 404
  "message": "404 Not Found"
}
```

### Default Id Not Found Res
Where *errMsg* is a string literal parameter sent from the calling function.
```json
{
  "status": 404
  "message": errMsg
}
```

### Default Bad Request Res
Where *errMsg* is a string literal parameter sent from the calling function.
```json
{
  "status": 400
  "message": errMsg
}
```

### Default Unauthorized Interaction Res
Where *errMsg* is a string literal parameter sent from the calling function.
```json
{
  "status": 401
  "message": errMsg
}
```

_Note: The highlighted JSON is not actually invalid._