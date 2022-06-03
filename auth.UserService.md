# Class: UserService

[auth](../wiki/auth).UserService

## Implements

- [`UserServiceContract`](../wiki/auth.UserServiceContract)<[`ApplicationUser`](../wiki/auth.ApplicationUser)\>

## Table of contents

### Constructors

- [constructor](../wiki/auth.UserService#constructor-1)

### Properties

- [users](../wiki/auth.UserService#users-1)

### Methods

- [createFromExternalUserData](../wiki/auth.UserService#createfromexternaluserdata-1)
- [getOneByExternalId](../wiki/auth.UserService#getonebyexternalid-1)
- [getOneById](../wiki/auth.UserService#getonebyid-1)
- [getOneByUsernameAndPassword](../wiki/auth.UserService#getonebyusernameandpassword-1)
- [updateFromExternalUserData](../wiki/auth.UserService#updatefromexternaluserdata-1)

## Constructors

### constructor

• **new UserService**()

## Properties

### users

• `Private` **users**: [`ApplicationUser`](../wiki/auth.ApplicationUser)[]

#### Defined in

[packages/auth/examples/services/user.service.ts:10](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/examples/services/user.service.ts#L10)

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

[UserServiceContract](../wiki/auth.UserServiceContract).[createFromExternalUserData](../wiki/auth.UserServiceContract#createfromexternaluserdata-1)

#### Defined in

[packages/auth/examples/services/user.service.ts:44](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/examples/services/user.service.ts#L44)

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

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByExternalId](../wiki/auth.UserServiceContract#getonebyexternalid-1)

#### Defined in

[packages/auth/examples/services/user.service.ts:31](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/examples/services/user.service.ts#L31)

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

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneById](../wiki/auth.UserServiceContract#getonebyid-1)

#### Defined in

[packages/auth/examples/services/user.service.ts:27](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/examples/services/user.service.ts#L27)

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

[UserServiceContract](../wiki/auth.UserServiceContract).[getOneByUsernameAndPassword](../wiki/auth.UserServiceContract#getonebyusernameandpassword-1)

#### Defined in

[packages/auth/examples/services/user.service.ts:35](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/examples/services/user.service.ts#L35)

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

[UserServiceContract](../wiki/auth.UserServiceContract).[updateFromExternalUserData](../wiki/auth.UserServiceContract#updatefromexternaluserdata-1)

#### Defined in

[packages/auth/examples/services/user.service.ts:51](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/examples/services/user.service.ts#L51)
