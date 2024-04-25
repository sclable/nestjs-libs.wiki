# Class: UserService

[auth](../wiki/auth).UserService

## Implements

- [`UserServiceContract`](../wiki/auth.UserServiceContract)\<[`ApplicationUser`](../wiki/auth.ApplicationUser)\>

## Table of contents

### Constructors

- [constructor](../wiki/auth.UserService#constructor)

### Properties

- [users](../wiki/auth.UserService#users)

### Methods

- [createFromExternalUserData](../wiki/auth.UserService#createfromexternaluserdata)
- [getOneByExternalId](../wiki/auth.UserService#getonebyexternalid)
- [getOneById](../wiki/auth.UserService#getonebyid)
- [getOneByUsernameAndPassword](../wiki/auth.UserService#getonebyusernameandpassword)
- [updateFromExternalUserData](../wiki/auth.UserService#updatefromexternaluserdata)

## Constructors

### constructor

• **new UserService**(): [`UserService`](../wiki/auth.UserService)

#### Returns

[`UserService`](../wiki/auth.UserService)

## Properties

### users

• `Private` **users**: [`ApplicationUser`](../wiki/auth.ApplicationUser)[]

#### Defined in

[packages/auth/examples/services/user.service.ts:10](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/examples/services/user.service.ts#L10)

## Methods

### createFromExternalUserData

▸ **createFromExternalUserData**(`userData`): `UserID`

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID`

#### Implementation of

[UserServiceContract](../wiki/auth.UserServiceContract).[createFromExternalUserData](../wiki/auth.UserServiceContract#createfromexternaluserdata)

#### Defined in

[packages/auth/examples/services/user.service.ts:44](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/examples/services/user.service.ts#L44)

___

### getOneByExternalId

▸ **getOneByExternalId**(`id`): ``null`` \| [`ApplicationUser`](../wiki/auth.ApplicationUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

``null`` \| [`ApplicationUser`](../wiki/auth.ApplicationUser)

#### Implementation of

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByExternalId](../wiki/auth.UserServiceContract#getonebyexternalid)

#### Defined in

[packages/auth/examples/services/user.service.ts:31](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/examples/services/user.service.ts#L31)

___

### getOneById

▸ **getOneById**(`id`): ``null`` \| [`ApplicationUser`](../wiki/auth.ApplicationUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

``null`` \| [`ApplicationUser`](../wiki/auth.ApplicationUser)

#### Implementation of

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneById](../wiki/auth.UserServiceContract#getonebyid)

#### Defined in

[packages/auth/examples/services/user.service.ts:27](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/examples/services/user.service.ts#L27)

___

### getOneByUsernameAndPassword

▸ **getOneByUsernameAndPassword**(`username`, `password`): ``null`` \| [`ApplicationUser`](../wiki/auth.ApplicationUser)

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |

#### Returns

``null`` \| [`ApplicationUser`](../wiki/auth.ApplicationUser)

#### Implementation of

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByUsernameAndPassword](../wiki/auth.UserServiceContract#getonebyusernameandpassword)

#### Defined in

[packages/auth/examples/services/user.service.ts:35](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/examples/services/user.service.ts#L35)

___

### updateFromExternalUserData

▸ **updateFromExternalUserData**(`userData`): `UserID`

#### Parameters

| Name | Type |
| :------ | :------ |
| `userData` | [`AuthProviderUserContract`](../wiki/auth.AuthProviderUserContract) |

#### Returns

`UserID`

#### Implementation of

[UserServiceContract](../wiki/auth.UserServiceContract).[updateFromExternalUserData](../wiki/auth.UserServiceContract#updatefromexternaluserdata)

#### Defined in

[packages/auth/examples/services/user.service.ts:51](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/examples/services/user.service.ts#L51)
