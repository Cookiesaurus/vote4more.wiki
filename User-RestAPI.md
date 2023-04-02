All methods below reside within a *user* endpoint like `api/user`.

## createUser() 
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |
| firstName | `string` |
| lastName | `string` |
| email | `string` |
| password | `string` |
| isActive | `boolean` |
| type | `number from 0-3` |

Creates a user.

### Returns

- Default Success Response

## getUser()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Returns a user record.

Is called by: [`deleteUser()`](https://github.com/Cookiesaurus/vote4more/wiki/User-RestAPI#deleteuser)

### Constraints

- id must exist in the user array

### Returns

- Default Success Response
- Default Id Not Found Res (errMsg: `Unable to find the given user with an id of ${id}.`)
- Default Unauthorized Interaction Res *This will be returned if the user does not exist.*

## getUsers() 
| Parameter Name | Data Type |
| ---- | ----------- |
| array[id] | `Array<number>` |

Gets multiple users from a user array.

### Constraints

- user array must exist

### Returns

- Default Success Response
- Default Id Not Found Res (errMsg: `Unable to find the given users with ids of ${array[id]}.`)
- Default Unauthorized Interaction Res *This will be returned if the users don't exist.*


## updateUser() 
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |
| attribute | `string` |
| newValue | `string` |

Updates a field of a given user.

### Constraints

- id must exist in the user array

### Returns

- Default Success Response
- Default Id Not Found Res (errMsg: `Unable to find the given user with an id of ${id}.`)
- Default Unauthorized Interaction Res *This will be returned if the user does not exist.*

## deleteUser()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Deletes a user. 

### Constraints

- id must exist in the user array

### Returns

- Default Success Response
- Default Id Not Found Res (errMsg: `Unable to find the given user with an id of ${id}.`)
- Default Unauthorized Interaction Res *This will be returned if the user does not exist.*

## upgradeVoter()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Upgrades a voter into an employee.

### Constraints

- id must exist in the user array
- derivedType must be 0 (Voter)

### Returns

- Default Success Response
- Default Id Not Found Res (errMsg: `Unable to find the given user with an id of ${id}.`)
- Default Unauthorized Interaction Res *This will be returned if the user does not exist.*

## upgradeEmployee()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Upgrades an employee into an admin.

### Constraints

- id must exist in the user array
- derivedType must be 1 (Employee)

### Returns

- Default Success Response
- Default Id Not Found Res (errMsg: `Unable to find the given user with an id of ${id}.`)
- Default Unauthorized Interaction Res *This will be returned if the user does not exist.*
