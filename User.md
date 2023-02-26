### createUser() 
| id | `number` |
| firstName | `string` |
| lastName | `string` |
| email | `string` |
| password | `string` |
| isActive | `boolean` |
| type | `number from 0-3` |

Creates a user

### getUser()
| id | `number` |

Gets a user

### getUsers() 
| array[id] | `Array<number>` |

Gets multiple users from a user array

### updateUser() 
| id | `number` |
| attribute | `string` |
| newValue | `string` |

Updates a field of a given user

### deleteUser()
| id | `number` |

Deletes a user

### upgradeVoter()
| id | `number` |

Upgrades a voter into an employee

### upgradeEmployee()
| id | `number` |

Upgrades an employee into an admin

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

- Default Success Response
- Default Id Not Found (`Unable to find the given ${type} with an id of ${id}.`)

### Default Id Not Found Example
```json
{
  "status": 404
  "msg": "Unable to find the given group with an id of 2."
}
