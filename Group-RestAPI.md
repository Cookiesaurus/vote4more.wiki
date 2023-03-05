All methods below reside within a *group* endpoint like `api/group`.

## createGroup(...args)
| Parameter Name | Data Type | 
| ----- | ------ |
|groupName|`String`|

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Creates a group.

### Returns
- Default Success Res
- Default Bad Request Res (errMsg: `The field id was found poorly formatted.`)
- Default Unauthorized Interaction Res *(This will be returned if the user is not logged in.)*

## getGroups(...args)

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

## updateGroup(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| groupId | `number` |
| groupName | `string` | 

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Updates the name of a given group.

### Returns
- Default Success Res
- Default Bad Request Res (errMsg: `The field id was found poorly formatted.`) or (errMsg: `The field groupName already exists.`)
- Default Unauthorized Interaction Res *(This will be returned if the user is not logged in.)*