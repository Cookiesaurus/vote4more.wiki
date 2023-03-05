All methods below reside within a *vote* endpoint like `api/vote`.

## createVote(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ballotId | `number` |
| content| <a href="Ballot-&-Vote-Content-Property">See More</a> |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Inserts a Vote into the database associated with a Ballot.

### Constraints
- *ballotId* must reference an existing ballot.

### Returns

- Default Success Res
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given ballot with an id of 2."
}
```

## updateVote(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ballotId | `number` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Updates an existing Vote in the database.

### Contraints
- *ballotId* must reference an existing ballotId.

### Returns

- Default Success Res
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

## getVote(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Returns a specific Vote object.

### Returns

- Default Success Res **with payload, see example below**
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The field id was found poorly formatted.`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

#### Success Example
```json
{
  "status": 200
  "message": "ok",
  "body": {
    "vote": {
       [
         [ 0 ],
         [ 1, 2 ],
         [ 1 ]
       ]
    }
  }
}
```

## getVotes(...args)

| Parameter Name | Data Type |
| --- | --- |
| ballotId | `number` | 

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Returns all Votes associated with a single Ballot.

### Constraints
- *ballotId* must reference an existing ballot.

### Returns

- Default Success Res **with payload, see example below**
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

#### Success Example
```json
{
  "status": 200
  "message": "ok",
  "body": {
    "votes": [
      {
        [
          [ 0 ],
          [ 1, 2 ],
          [ 1 ]
        ]
      },
      {
        [
          [ 0 ],
          [ 1, 2, 4 ]
        ]
      }
    ]
  }
}
```

## deleteVote(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `DELETE` |

Deletes an existing Vote in the database.

### Returns

- Default Success Res **If a given id isn't found, success is still returned as the entity does not exists.**
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*