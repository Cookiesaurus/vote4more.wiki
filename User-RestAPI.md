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

### Returns

- Default Success Response

## getUsers() 
| Parameter Name | Data Type |
| ---- | ----------- |
| array[id] | `Array<number>` |

Gets multiple users from a user array.

### Returns

- Default Success Response

## updateUser() 
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |
| attribute | `string` |
| newValue | `string` |

Updates a field of a given user.

### Returns

- Default Success Response

## deleteUser()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Deletes a user.

### Returns

- Default Success Response

## upgradeVoter()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Upgrades a voter into an employee.

### Returns

- Default Success Response

## upgradeEmployee()
| Parameter Name | Data Type |
| ---- | ----------- |
| id | `number` |

Upgrades an employee into an admin.

### Returns

- Default Success Response
