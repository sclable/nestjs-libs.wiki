# Interface: UserServiceContract\<UserType\>

[auth](../wiki/auth).UserServiceContract

## Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

## Hierarchy

- **`UserServiceContract`**

  ↳ [`TestUserServiceContract`](../wiki/auth.TestUserServiceContract)

## Implemented by

- [`UserService`](../wiki/auth.UserService)

## Table of contents

### Methods

- [createFromExternalUserData](../wiki/auth.UserServiceContract#createfromexternaluserdata)
- [getOneByExternalId](../wiki/auth.UserServiceContract#getonebyexternalid)
- [getOneById](../wiki/auth.UserServiceContract#getonebyid)
- [getOneByUsernameAndPassword](../wiki/auth.UserServiceContract#getonebyusernameandpassword)
- [updateFromExternalUserData](../wiki/auth.UserServiceContract#updatefromexternaluserdata)

## Methods

### createFromExternalUserData

▸ **createFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:11](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/contracts/user-service.contract.ts#L11)

___

### getOneByExternalId

▸ **getOneByExternalId**(`externalId`): ``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalId` | `UserID` |

#### Returns

``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:6](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/contracts/user-service.contract.ts#L6)

___

### getOneById

▸ **getOneById**(`userId`): ``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `UserID` |

#### Returns

``null`` \| `UserType` \| `Promise`\<``null`` \| `UserType`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/contracts/user-service.contract.ts#L5)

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

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/contracts/user-service.contract.ts#L7)

___

### updateFromExternalUserData

▸ **updateFromExternalUserData**(`userData`): `UserID` \| `Promise`\<`UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID` \| `Promise`\<`UserID`\>

#### Defined in

[packages/auth/src/contracts/user-service.contract.ts:12](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/contracts/user-service.contract.ts#L12)
