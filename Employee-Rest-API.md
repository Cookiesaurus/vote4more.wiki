## Employee RestAPI Documentation

### createEmployee()

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `string` |
| ballots | `Array<numbers>` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Inserts an employee into the table.

### Returns

- Default Success Response
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Ballots Not Found (`Unable to find the given ${type} with a ballot of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```

### Default Ballot Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the Ballot with id of 2."
}
```

### Default Unauthorized Action
```json
{
  "status": 401
  "msg": "Unable to perform action with current authorization level"
}
```

### deleteEmployee()

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `string` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Deletes an employee into the table.

### Returns

- Default Success Response
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)
- Default Unauthorized Action(`Unable to perform action with current authorization level`)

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
