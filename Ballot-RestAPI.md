## Ballot RestAPI Documentation

### createBallot()

| Parameter Name | Data Type |
| ---- | ----------- |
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
| content | `string` |
| isMajority | `boolean` |
| enableWriteIn | `boolean` |

| Meta | Value |
| ---- | ----- |
| Authorization | *Required* |
| Method | `POST` |

Inserts a ballot into the database.

### Returns

- Default Success Res
- Default Id Not Found Res (errMsg: `Unable to find the given ${type} with an id of ${id}.`)
- Default Bad Request Res (errMsg: `The following field ${fieldName} is poorly formatted.`)

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
```