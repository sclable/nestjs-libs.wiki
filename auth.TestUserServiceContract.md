# Interface: TestUserServiceContract<UserType\>

[auth](../wiki/auth).TestUserServiceContract

## Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

## Hierarchy

- [`UserServiceContract`](../wiki/auth.UserServiceContract)<`UserType`\>

  ↳ **`TestUserServiceContract`**

## Table of contents

### Methods

- [createFromExternalUserData](../wiki/auth.TestUserServiceContract#createfromexternaluserdata-1)
- [getOneByExternalId](../wiki/auth.TestUserServiceContract#getonebyexternalid-1)
- [getOneById](../wiki/auth.TestUserServiceContract#getonebyid-1)
- [getOneByUsernameAndPassword](../wiki/auth.TestUserServiceContract#getonebyusernameandpassword-1)
- [getTestUser](../wiki/auth.TestUserServiceContract#gettestuser-1)
- [updateFromExternalUserData](../wiki/auth.TestUserServiceContract#updatefromexternaluserdata-1)

## Methods

### createFromExternalUserData

▸ **createFromExternalUserData**(`userData`): `UserID` \| `Promise`<`UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID` \| `Promise`<`UserID`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[createFromExternalUserData](../wiki/auth.UserServiceContract#createfromexternaluserdata-1)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/contracts/user-service.contract.ts#L11)

___

### getOneByExternalId

▸ **getOneByExternalId**(`externalId`): ``null`` \| `UserType` \| `Promise`<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalId` | `UserID` |

#### Returns

``null`` \| `UserType` \| `Promise`<``null`` \| `UserType`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByExternalId](../wiki/auth.UserServiceContract#getonebyexternalid-1)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/contracts/user-service.contract.ts#L6)

___

### getOneById

▸ **getOneById**(`userId`): ``null`` \| `UserType` \| `Promise`<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `UserID` |

#### Returns

``null`` \| `UserType` \| `Promise`<``null`` \| `UserType`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneById](../wiki/auth.UserServiceContract#getonebyid-1)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/contracts/user-service.contract.ts#L5)

___

### getOneByUsernameAndPassword

▸ **getOneByUsernameAndPassword**(`username`, `password`): ``null`` \| `UserType` \| `Promise`<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |

#### Returns

``null`` \| `UserType` \| `Promise`<``null`` \| `UserType`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByUsernameAndPassword](../wiki/auth.UserServiceContract#getonebyusernameandpassword-1)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/contracts/user-service.contract.ts#L7)

___

### getTestUser

▸ **getTestUser**(): `UserType` \| `Promise`<`UserType`\>

#### Returns

`UserType` \| `Promise`<`UserType`\>

#### Defined in

[packages/auth/src/contracts/test-user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/contracts/test-user-service.contract.ts#L6)

___

### updateFromExternalUserData

▸ **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`<`UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID` \| `Promise`<`UserID`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[updateFromExternalUserData](../wiki/auth.UserServiceContract#updatefromexternaluserdata-1)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/contracts/user-service.contract.ts#L12)
