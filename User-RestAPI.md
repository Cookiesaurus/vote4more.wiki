## createUser() 
| id | `number` |
| firstName | `string` |
| lastName | `string` |
| email | `string` |
| password | `string` |
| isActive | `boolean` |
| type | `number from 0-3` |

Creates a user
### Returns

- Default Success Response


## getUser()
| id | `number` |

Gets a user

### Returns

- Default Success Response

## getUsers() 
| array[id] | `Array<number>` |

Gets multiple users from a user array

### Returns

- Default Success Response

## updateUser() 
| id | `number` |
| attribute | `string` |
| newValue | `string` |

Updates a field of a given user

### Returns

- Default Success Response

## deleteUser()
| id | `number` |

Deletes a user

### Returns

- Default Success Response

## upgradeVoter()
| id | `number` |

Upgrades a voter into an employee

### Returns

- Default Success Response

## upgradeEmployee()
| id | `number` |

Upgrades an employee into an admin

### Returns

- Default Success Response
