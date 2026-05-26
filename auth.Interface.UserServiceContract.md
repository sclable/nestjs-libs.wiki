[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / UserServiceContract

# Interface: UserServiceContract\<UserType\>

Defined in: [packages/auth/src/contracts/user-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/auth/src/contracts/user-service.contract.ts#L4)

## Extended by

- [`TestUserServiceContract`](../wiki/auth.Interface.TestUserServiceContract)

## Type Parameters

### UserType

`UserType` *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Methods

### createFromExternalUserData()

> **createFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

Defined in: [packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/auth/src/contracts/user-service.contract.ts#L11)

#### Parameters

##### userData

[`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

***

### getOneByExternalId()

> **getOneByExternalId**(`externalId`): `UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

Defined in: [packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/auth/src/contracts/user-service.contract.ts#L6)

#### Parameters

##### externalId

`UserID`

#### Returns

`UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

***

### getOneById()

> **getOneById**(`userId`): `UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

Defined in: [packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/auth/src/contracts/user-service.contract.ts#L5)

#### Parameters

##### userId

`UserID`

#### Returns

`UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

***

### getOneByUsernameAndPassword()

> **getOneByUsernameAndPassword**(`username`, `password`): `UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

Defined in: [packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/auth/src/contracts/user-service.contract.ts#L7)

#### Parameters

##### username

`string`

##### password

`string`

#### Returns

`UserType` \| `Promise`\<`UserType` \| `null`\> \| `null`

***

### updateFromExternalUserData()

> **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

Defined in: [packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/auth/src/contracts/user-service.contract.ts#L12)

#### Parameters

##### userData

[`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>
