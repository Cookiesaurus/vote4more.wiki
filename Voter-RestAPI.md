## Voter RestAPI Documentation

### getVoters(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ids | `Array<voterId>` |
| groups | `Array<Group>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Returns one or more Voter objects. If no parameters are given, returns all Voters.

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
    "voters": [
      // Serialized Voter objects
    ]
  }
}
```

### addGroups(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ids | `Array<voterId>` |
| groups | `Array<Group>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Updates one or more Voters by adding one or more Groups. Returns number of records updated. If no Voter ID is given, updates all Voters; if no Group ID is given, updates with all Groups.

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
    "voters": [
      // Serialized Voter objects
    ]
  }
}
```

### removeGroups(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| ids | `Array<voterId>` |
| groups | `Array<Group>` |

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
    "voters": x
  }
}
```