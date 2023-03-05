All methods below reside within an *employee* endpoint like `api/employee`.

## addBallotID()

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `string` |
| ballotIDarray | 'Array<numbers> |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Adds all of the ballotIDs in the array to the array of Employee and skips over if it already is within the array.

### Returns

- Default Success Response
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default BallotId Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "10 changes were made"
}
```

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```

### Default Unauthorized Action
```json
{
  "status": 401
  "msg": "Unable to perform action with current authorization level"
}
```

## removeBallotID()

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `string` |
| ballotIDArray | `Array<numbers>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Removes all ballotIDs that match between the ballotIDArray and the array of Employee.

### Returns

- Default Success Response(`Success: changes were made`)
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default BallotId Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "10 changes were made"
}
```

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```

### Default Unauthorized Action
```json
{
  "status": 401
  "msg": "Unable to perform action with current authorization level"
}
```
## replaceBallotID()

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `string` |
| ballotIDArray | `Array<numbers>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Completely replaces the array within Employee with the array passed in

### Returns

- Default Success Response(`Success: changes were made`)
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default BallotId Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "10 changes were made"
}
```

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```

### Default Unauthorized Action
```json
{
  "status": 401
  "msg": "Unable to perform action with current authorization level"
}
```
## getEmployeeBallots()

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `string` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Gets the all ballots that said employee has access to.

### Returns

- Default Success Response(`Success: ${ballots}`)
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "Employee is part of 10 ballots"
}
```

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```

### Default Unauthorized Action
```json
{
  "status": 401
  "msg": "Unable to perform action with current authorization level"
}
```

