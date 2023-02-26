### getGroups(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| groups | `Array<groupName>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Returns one or more Group objects. If no parameter is given, returns all Groups.

### Returns

- Default Success Res **with payload, see example below**
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The field id was found poorly formatted.`)
- Default Unauthorized Interaction Res *(This will be returned if the user is not logged in.)*

#### Success Example
```json
{
  "status": 200
  "message": "ok",
  "body": {
    "groups": [
      // Serialized Group objects
    ]
  }
}
```

### addBallots(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ballots | `Array<ballotId>` |
| groups | `Array<groupName>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `UPDATE` |

Updates one or more Groups by adding one or more Ballots. Returns number of records updated. If no Ballot ID is given, adds all Ballots to given Groups; if no Group names are given, add given Ballots to all Groups.

### Returns

- Default Success Res **with payload, see example below**
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The field id was found poorly formatted.`)
- Default Unauthorized Interaction Res *(This will be returned if the user is not logged in.)*

#### Success Example
```json
{
  "status": 200
  "message": "ok",
  "body": {
    "groups": [
      // Serialized Group objects
    ]
  }
}
```

### removeBallots(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ballots | `Array<ballotId>` |
| groups | `Array<groupName>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Updates one or more Voters by removing one or more Groups. Returns number of records updated. If no Voter ID is given, removes given Groups from all Voters; if no Group ID is given, removes given Voters from all Groups.

### Returns

- Default Success Res **with payload, see example below**
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The field id was found poorly formatted.`)
- Default Unauthorized Interaction Res *(This will be returned if the user is not logged in.)*

#### Success Example
```json
{
  "status": 200
  "message": "ok",
  "body": {
    "groups": x
  }
}
```