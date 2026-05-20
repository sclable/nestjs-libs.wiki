[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / UserService

# Class: UserService

Defined in: [packages/auth/examples/services/user.service.ts:9](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/examples/services/user.service.ts#L9)

## Implements

- [`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUser`](../wiki/auth.Interface.ApplicationUser)\>

## Constructors

### Constructor

> **new UserService**(): `UserService`

#### Returns

`UserService`

## Methods

### createFromExternalUserData()

> **createFromExternalUserData**(`userData`): `UserID`

Defined in: [packages/auth/examples/services/user.service.ts:44](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/examples/services/user.service.ts#L44)

#### Parameters

##### userData

[`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`createFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#createfromexternaluserdata)

***

### getOneByExternalId()

> **getOneByExternalId**(`id`): [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser) \| `null`

Defined in: [packages/auth/examples/services/user.service.ts:31](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/examples/services/user.service.ts#L31)

#### Parameters

##### id

`string`

#### Returns

[`ApplicationUser`](../wiki/auth.Interface.ApplicationUser) \| `null`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByExternalId`](../wiki/auth.Interface.UserServiceContract#getonebyexternalid)

***

### getOneById()

> **getOneById**(`id`): [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser) \| `null`

Defined in: [packages/auth/examples/services/user.service.ts:27](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/examples/services/user.service.ts#L27)

#### Parameters

##### id

`string`

#### Returns

[`ApplicationUser`](../wiki/auth.Interface.ApplicationUser) \| `null`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneById`](../wiki/auth.Interface.UserServiceContract#getonebyid)

***

### getOneByUsernameAndPassword()

> **getOneByUsernameAndPassword**(`username`, `password`): [`ApplicationUser`](../wiki/auth.Interface.ApplicationUser) \| `null`

Defined in: [packages/auth/examples/services/user.service.ts:35](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/examples/services/user.service.ts#L35)

#### Parameters

##### username

`string`

##### password

`string`

#### Returns

[`ApplicationUser`](../wiki/auth.Interface.ApplicationUser) \| `null`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`getOneByUsernameAndPassword`](../wiki/auth.Interface.UserServiceContract#getonebyusernameandpassword)

***

### updateFromExternalUserData()

> **updateFromExternalUserData**(`userData`): `UserID`

Defined in: [packages/auth/examples/services/user.service.ts:51](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/examples/services/user.service.ts#L51)

#### Parameters

##### userData

[`AuthProviderUserContract`](../wiki/auth.Interface.AuthProviderUserContract)

#### Returns

`UserID`

#### Implementation of

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract).[`updateFromExternalUserData`](../wiki/auth.Interface.UserServiceContract#updatefromexternaluserdata)
