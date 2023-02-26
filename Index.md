# Welcome to the vote4more wiki!

**(Define coding standards here!)**

### Default Success Res
```json
{
  "status": 200,
  "message": "ok"
}
```

### Default Id Not Found Res
Where *errMsg* is a parameter sent from the calling function.
```json
{
  "status": 404
  "message": errMsg
}
```