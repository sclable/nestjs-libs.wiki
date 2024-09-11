[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / TestUserServiceContract

# Interface: TestUserServiceContract\<UserType\>

## Extends

- [`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<`UserType`\>

## Type Parameters

• **UserType** *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Methods

### createFromExternalUserData()

> **createFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

• **userData**: [`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`createFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#createfromexternaluserdata)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/contracts/user-service.contract.ts#L11)

***

### getOneByExternalId()

> **getOneByExternalId**(`externalId`): `null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Parameters

• **externalId**: `UserID`

#### Returns

`null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByExternalId`](../wiki/auth.Interface.UserServiceContract#getonebyexternalid)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/contracts/user-service.contract.ts#L6)

***

### getOneById()

> **getOneById**(`userId`): `null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Parameters

• **userId**: `UserID`

#### Returns

`null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneById`](../wiki/auth.Interface.UserServiceContract#getonebyid)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/contracts/user-service.contract.ts#L5)

***

### getOneByUsernameAndPassword()

> **getOneByUsernameAndPassword**(`username`, `password`): `null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Parameters

• **username**: `string`

• **password**: `string`

#### Returns

`null` \| `UserType` \| `Promise`\<`null` \| `UserType`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByUsernameAndPassword`](../wiki/auth.Interface.UserServiceContract#getonebyusernameandpassword)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/contracts/user-service.contract.ts#L7)

***

### getTestUser()

> **getTestUser**(): `UserType` \| `Promise`\<`UserType`\>

#### Returns

`UserType` \| `Promise`\<`UserType`\>

#### Defined in

[packages/auth/src/contracts/test-user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/contracts/test-user-service.contract.ts#L6)

***

### updateFromExternalUserData()

> **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

• **userData**: [`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Inherited from

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`updateFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#updatefromexternaluserdata)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/contracts/user-service.contract.ts#L12)
