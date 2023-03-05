## Generic Responses

The following are generic responses called by several functions throughout the application:

### Default Success Res
```json
{
  "message": "ok"
}
```

### Default Not Found Res
```json
{
  "message": "404 Not Found"
}
```

### Default Id Not Found Res
Where *errMsg* is a string literal parameter sent from the calling function.
```json
{
  "message": errMsg
}
```

### Default Bad Request Res
Where *errMsg* is a string literal parameter sent from the calling function.
```json
{
  "message": errMsg
}
```

### Default Unauthorized Interaction Res
Where *errMsg* is a string literal parameter sent from the calling function.
```json
{
  "message": errMsg
}
```

_Note: The highlighted JSON is not actually invalid._