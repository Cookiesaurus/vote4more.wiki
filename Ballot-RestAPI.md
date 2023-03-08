# Ballot Service Layer

All methods below reside within a *ballot* endpoint like `api/ballot`.

## createBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| title | `string` |
| creationDate | `string` |
| openingDate | `string` |
| completionDate | `string` |
| ownerId | `number` |
| contributors | `Array<number>` |
| candidate | `Array<User>` |
| goals | `Array<string>` |
| status | `string` |
| location | `string` |
| voted | `Array<number>` |
| groups | `Array<number>` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |
| enableWriteIn | `boolean` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Handles a request for ballot insertion.

### Returns

- Default Success Res
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.` or errMsg: `A specific message from a failure of the constraints`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```
### Bad Request from Failed Constraint
```json
{
  "status": 400
  "msg": "The following field openingDate was set to occur before completionDate."
}
```

## updateBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |
| title | `string` |
| creationDate | `string` |
| openingDate | `string` |
| completionDate | `string` |
| ownerId | `number` |
| contributors | `Array<number>` |
| status | `string` |
| location | `string` |
| voted | `Array<number>` |
| groups | `Array<number>` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |
| enableWriteIn | `boolean` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Handles an update request for a ballot.

### Returns

- Default Success Res
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

## getBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |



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
    "ballot": {
      "Questions": [
        {
          "title": "...",
          "type": "radio", // Valid values include "radio" or "multi"
          "options": [
            {
              "OptionImg": "...",
              "OptionName": "...",
              "OptionDesc": "...",
            },
            {
              "OptionImg": "...",
              "OptionName": "...",
              "OptionDesc": "...",
            },
            {
              "OptionImg": "...",
              "OptionName": "...",
              "OptionDesc": "...",
            }
          ],
          "writeIn": "..." // Value may be omitted from presentation if write-ins are disabled for this ballot
        },
        {
          "title": "...",
          "type": "multi", // Multi means the *selection* array can contain more than 1 element
          "options": [
            {
              "OptionImg": "...",
              "OptionName": "...",
              "OptionDesc": "...",
            },
            {
              "OptionImg": "...",
              "OptionName": "...",
              "OptionDesc": "...",
            },
            {
              "OptionImg": "...",
              "OptionName": "...",
              "OptionDesc": "...",
            }
          ],
          "writeIn": "..."
        },
        // More entries can exists below..
      ]
    }
  }
}
```

## getBallots()

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `GET` |

Returns all Ballots.

### Returns

- Default Success Res **with payload, see example below**
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

#### Success Example
```json
{
  "status": 200
  "message": "ok",
  "body": {
    "ballots": [
      {
        "Questions": [
          {
            "title": "...",
            "type": "radio", // Valid values include "radio" or "multi"
            "options": [
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              },
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              },
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              }
            ],
            "writeIn": "..." // Value may be omitted from presentation if write-ins are disabled for this ballot
          },
          {
            "title": "...",
            "type": "multi", // Multi means the *selection* array can contain more than 1 element
            "options": [
              {
                "OptionImg": "...",
                "zOptionName": "...",
                "OptionDesc": "...",
              },
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              },
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              }
            ],
            "writeIn": "..."
          },
          // More entries can exists below..
        ]
      },
      {
        "Questions": [
          {
            "title": "...",
            "type": "radio", // Valid values include "radio" or "multi"
            "options": [
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              },
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              },
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              }
            ],
            "writeIn": "..." // Value may be omitted from presentation if write-ins are disabled for this ballot
          },
          {
            "title": "...",
            "type": "multi", // Multi means the *selection* array can contain more than 1 element
            "options": [
              {
                "OptionImg": "...",
                "OptionName": "...",
                "OptionDesc": "...",
              },              
            ],
            "writeIn": "..."
          },
          // More entries can exists below..
        ]
      }
    ]
  }
}
```

## deleteBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `DELETE` |

Deletes an existing Ballot in the database.

### Returns

- Default Success Res **If a given id isn't found, success is still returned as the entity does not exists.**
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.`)
- Default Unauthorized Interaction Res *This will be returned if the user is not logged in.*

# Ballot Business Layer

## createBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| title | `string` |
| creationDate | `string` |
| openingDate | `string` |
| completionDate | `string` |
| ownerId | `number` |
| contributors | `Array<number>` |
| candidate | `Array<User>` |
| goals | `Array<string>` |
| status | `string` |
| location | `string` |
| voted | `Array<number>` |
| groups | `Array<number>` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |
| enableWriteIn | `boolean` |

Validates the following constraints the delegates to the Data Layer.

### Constraints
- *creationDate* must occur before the *openingDate*.
- *openingDate* must occur before the *completionDate*.
- *ownerId* must reference an existing Employee.
- *contributors* can be empty or must reference Employees that exists within the database.
- *groups* must reference existing group(s).

## updateBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |
| title | `string` |
| creationDate | `string` |
| openingDate | `string` |
| completionDate | `string` |
| ownerId | `number` |
| contributors | `Array<number>` |
| status | `string` |
| location | `string` |
| voted | `Array<number>` |
| groups | `Array<number>` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |
| enableWriteIn | `boolean` |

Validates the following constraints and delegates to the Data Layer.

### Constraints
- *id* must reference an existing ballot.
- *creationDate* must occur before the *openingDate*.
- *openingDate* must occur before the *completionDate*.
- *ownerId* must reference an existing employee.
- *contributors* can be empty or must reference employees that exists within the database.
- *groups* must reference existing groups.

## getBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Validates the following constraint(s) and delegates to the Data Layer.

### Constraints
- *id* must reference an existing ballot.

## deleteBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Validates that the given ballot is eligible for deletion and delegates off deletion delegates deletion of to the data layer.

# Ballot Data Layer

## createBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| title | `string` |
| creationDate | `string` |
| openingDate | `string` |
| completionDate | `string` |
| ownerId | `number` |
| contributors | `Array<number>` |
| candidate | `Array<User>` |
| goals | `Array<string>` |
| status | `string` |
| location | `string` |
| voted | `Array<number>` |
| groups | `Array<number>` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |
| enableWriteIn | `boolean` |

Inserts a provided ballot into the database.

### Returns
An id of the given ballot.

## updateBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |
| title | `string` |
| creationDate | `string` |
| openingDate | `string` |
| completionDate | `string` |
| ownerId | `number` |
| contributors | `Array<number>` |
| status | `string` |
| location | `string` |
| voted | `Array<number>` |
| groups | `Array<number>` |
| content | <a href="Ballot-&-Vote-Content-Property">See More</a> |
| enableWriteIn | `boolean` |

Validates the following constraints and delegates to the Data Layer.

### Constraints
- *id* must reference an existing ballot.
- *creationDate* must occur before the *openingDate*.
- *openingDate* must occur before the *completionDate*.
- *ownerId* must reference an existing employee.
- *contributors* can be empty or must reference employees that exists within the database.
- *groups* must reference existing groups.

## getBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Validates the following constraint(s) and delegates to the Data Layer.

## deleteBallot(...args)

| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Validates that the given ballot is eligible for deletion and delegates off deletion delegates deletion of to the data layer.

