[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / UserService

# Class: UserService

## Implements

- [`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)\>

## Constructors

### new UserService()

> **new UserService**(): [`UserService`](../wiki/auth.Class.UserService)

#### Returns

[`UserService`](../wiki/auth.Class.UserService)

## Methods

### createFromExternalUserData()

> **createFromExternalUserData**(`userData`): `UserID`

#### Parameters

• **userData**: [`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`createFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#createfromexternaluserdata)

#### Defined in

[packages/auth/examples/services/user.service.ts:44](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/examples/services/user.service.ts#L44)

***

### getOneByExternalId()

> **getOneByExternalId**(`id`): `null` \| [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)

#### Parameters

• **id**: `string`

#### Returns

`null` \| [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByExternalId`](../wiki/auth.Interface.UserServiceContract#getonebyexternalid)

#### Defined in

[packages/auth/examples/services/user.service.ts:31](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/examples/services/user.service.ts#L31)

***

### getOneById()

> **getOneById**(`id`): `null` \| [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)

#### Parameters

• **id**: `string`

#### Returns

`null` \| [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneById`](../wiki/auth.Interface.UserServiceContract#getonebyid)

#### Defined in

[packages/auth/examples/services/user.service.ts:27](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/examples/services/user.service.ts#L27)

***

### getOneByUsernameAndPassword()

> **getOneByUsernameAndPassword**(`username`, `password`): `null` \| [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)

#### Parameters

• **username**: `string`

• **password**: `string`

#### Returns

`null` \| [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByUsernameAndPassword`](../wiki/auth.Interface.UserServiceContract#getonebyusernameandpassword)

#### Defined in

[packages/auth/examples/services/user.service.ts:35](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/examples/services/user.service.ts#L35)

***

### updateFromExternalUserData()

> **updateFromExternalUserData**(`userData`): `UserID`

#### Parameters

• **userData**: [`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`updateFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#updatefromexternaluserdata)

#### Defined in

[packages/auth/examples/services/user.service.ts:51](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/examples/services/user.service.ts#L51)
