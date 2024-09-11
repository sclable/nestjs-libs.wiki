[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / UserServiceContract

# Interface: UserServiceContract\<UserType\>

## Extended by

- [`TestUserServiceContract`](../wiki/auth.Interface.TestUserServiceContract)

## Type Parameters

• **UserType** *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Methods

### createFromExternalUserData()

> **createFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

• **userData**: [`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/contracts/user-service.contract.ts#L11)

***

### getOneByExternalId()

> **getOneByExternalId**(`externalId`): `null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Parameters

• **externalId**: `UserID`

#### Returns

`null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/contracts/user-service.contract.ts#L6)

***

### getOneById()

> **getOneById**(`userId`): `null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Parameters

• **userId**: `UserID`

#### Returns

`null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/contracts/user-service.contract.ts#L5)

***

### getOneByUsernameAndPassword()

> **getOneByUsernameAndPassword**(`username`, `password`): `null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Parameters

• **username**: `string`

• **password**: `string`

#### Returns

`null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/contracts/user-service.contract.ts#L7)

***

### updateFromExternalUserData()

> **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

• **userData**: [`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/contracts/user-service.contract.ts#L12)
