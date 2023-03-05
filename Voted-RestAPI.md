All methods below reside within a *voted* endpoint like `api/voted`.

## hasVoted()

| Parameter Name | Data Type |
| ---- | ----------- |
| idArray | 'Array<strings>' |
| ballotID | 'string' |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Checks if all of the ids in the array have voted or not

### Layer

This function resides in the data access layer and is called from the business layer.

### Returns

- Default Success Response
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default BallotId Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "15 out of 15 have voted"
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

## getVoted()

| Parameter Name | Data Type |
| ---- | ----------- |
| ballotID | 'string' |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Checks if all of the ids in the array have voted or not

### Layer

This function resides in the data access layer and is called from the business layer.

### Returns

- Default Success Response
- Default BallotId Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "Joe Shmoe, Someone Else, has voted"
}
```

### Default Unauthorized Action
```json
{
  "status": 401
  "msg": "Unable to perform action with current authorization level"
}
```

## getBallots()

| Parameter Name | Data Type |
| ---- | ----------- |
| voterID | 'string' |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

gets the ballots that voter ID has voted on

### Layer

This function resides in the data access layer and is called from the business layer.

### Returns

- Default Success Response ('${voterID} has voted in $ballots}')
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "Voter ID has voted in ballots : 34, 29"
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

## addVote()

| Parameter Name | Data Type |
| ---- | ----------- |
| voterID | 'string' |
| ballotID | 'string' |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Adds a value to the table with the voterID and ballot ID

### Layer

This function resides in the data access layer and is called from the business layer.

### Returns

- Default Success Response 
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default BallotId Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Success
```json
{
  "status": 200
  "msg": "Successfully added voter"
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