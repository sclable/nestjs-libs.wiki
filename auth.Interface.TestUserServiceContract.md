[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / TestUserServiceContract

# Interface: TestUserServiceContract\<UserType\>

Defined in: [packages/auth/src/contracts/test-user-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/test-user-service.contract.ts#L4)

## Extends

- [`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<`UserType`\>

## Type Parameters

### UserType

`UserType` *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Methods

### createFromExternalUserData()

> **createFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

Defined in: [packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/user-service.contract.ts#L11)

#### Parameters

##### userData

[`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`createFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#createfromexternaluserdata)

***

### getOneByExternalId()

> **getOneByExternalId**(`externalId`): `UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

Defined in: [packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/user-service.contract.ts#L6)

#### Parameters

##### externalId

`UserID`

#### Returns

`UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByExternalId`](../wiki/auth.Interface.UserServiceContract#getonebyexternalid)

***

### getOneById()

> **getOneById**(`userId`): `UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

Defined in: [packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/user-service.contract.ts#L5)

#### Parameters

##### userId

`UserID`

#### Returns

`UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneById`](../wiki/auth.Interface.UserServiceContract#getonebyid)

***

### getOneByUsernameAndPassword()

> **getOneByUsernameAndPassword**(`username`, `password`): `UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

Defined in: [packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/user-service.contract.ts#L7)

#### Parameters

##### username

`string`

##### password

`string`

#### Returns

`UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByUsernameAndPassword`](../wiki/auth.Interface.UserServiceContract#getonebyusernameandpassword)

***

### getTestUser()

> **getTestUser**(): `UserType` \| `Promise`\<`UserType`\>

Defined in: [packages/auth/src/contracts/test-user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/test-user-service.contract.ts#L6)

#### Returns

`UserType` \| `Promise`\<`UserType`\>

***

### updateFromExternalUserData()

> **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

Defined in: [packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/contracts/user-service.contract.ts#L12)

#### Parameters

##### userData

[`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`updateFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#updatefromexternaluserdata)
