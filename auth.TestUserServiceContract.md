# Interface: TestUserServiceContract\<UserType\>

[auth](../wiki/auth).TestUserServiceContract

## Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

## Hierarchy

- [`UserServiceContract`](../wiki/auth.UserServiceContract)\<`UserType`\>

  ↳ **`TestUserServiceContract`**

## Table of contents

### Methods

- [createFromExternalUserData](../wiki/auth.TestUserServiceContract#createfromexternaluserdata)
- [getOneByExternalId](../wiki/auth.TestUserServiceContract#getonebyexternalid)
- [getOneById](../wiki/auth.TestUserServiceContract#getonebyid)
- [getOneByUsernameAndPassword](../wiki/auth.TestUserServiceContract#getonebyusernameandpassword)
- [getTestUser](../wiki/auth.TestUserServiceContract#gettestuser)
- [updateFromExternalUserData](../wiki/auth.TestUserServiceContract#updatefromexternaluserdata)

## Methods

### createFromExternalUserData

▸ **createFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[createFromExternalUserData](../wiki/auth.UserServiceContract#createfromexternaluserdata)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/contracts/user-service.contract.ts#L11)

___

### getOneByExternalId

▸ **getOneByExternalId**(`externalId`): ``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalId` | `UserID` |

#### Returns

``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByExternalId](../wiki/auth.UserServiceContract#getonebyexternalid)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/contracts/user-service.contract.ts#L6)

___

### getOneById

▸ **getOneById**(`userId`): ``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `UserID` |

#### Returns

``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneById](../wiki/auth.UserServiceContract#getonebyid)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/contracts/user-service.contract.ts#L5)

___

### getOneByUsernameAndPassword

▸ **getOneByUsernameAndPassword**(`username`, `password`): ``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |

#### Returns

``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByUsernameAndPassword](../wiki/auth.UserServiceContract#getonebyusernameandpassword)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/contracts/user-service.contract.ts#L7)

___

### getTestUser

▸ **getTestUser**(): `UserType` \| `Promise`\<`UserType`\>

#### Returns

`UserType` \| `Promise`\<`UserType`\>

#### Defined in

[packages/auth/src/contracts/test-user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/contracts/test-user-service.contract.ts#L6)

___

### updateFromExternalUserData

▸ **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Inherited from

[UserServiceContract](../wiki/auth.UserServiceContract).[updateFromExternalUserData](../wiki/auth.UserServiceContract#updatefromexternaluserdata)

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/contracts/user-service.contract.ts#L12)
