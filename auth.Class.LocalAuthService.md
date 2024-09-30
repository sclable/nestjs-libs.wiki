[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / LocalAuthService

# Class: LocalAuthService\<UserType\>

## Extends

- `AuthService`\<`UserType`\>

## Type Parameters

• **UserType** *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Constructors

### new LocalAuthService()

> **new LocalAuthService**\<`UserType`\>(`userService`, `jwtService`): [`LocalAuthService`](../wiki/auth.Class.LocalAuthService)\<`UserType`\>

#### Parameters

• **userService**: [`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<`UserType`\>

• **jwtService**: `JwtService`

#### Returns

[`LocalAuthService`](../wiki/auth.Class.LocalAuthService)\<`UserType`\>

#### Overrides

`AuthService<UserType>.constructor`

#### Defined in

[packages/auth/src/services/local-auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/local-auth.service.ts#L12)

## Properties

### jwtService

> `protected` `readonly` **jwtService**: `JwtService`

#### Inherited from

`AuthService.jwtService`

#### Defined in

[packages/auth/src/services/local-auth.service.ts:14](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/local-auth.service.ts#L14)

## Methods

### addToBlacklist()

> **addToBlacklist**(`jwtPayload`): `void`

#### Parameters

• **jwtPayload**: `JwtPayload`

#### Returns

`void`

#### Inherited from

`AuthService.addToBlacklist`

#### Defined in

[packages/auth/src/services/auth.service.ts:38](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/auth.service.ts#L38)

***

### decodeAuthorizationHeaderToken()

> **decodeAuthorizationHeaderToken**(`headerToken`): `JwtPayload`

#### Parameters

• **headerToken**: `string`

#### Returns

`JwtPayload`

#### Inherited from

`AuthService.decodeAuthorizationHeaderToken`

#### Defined in

[packages/auth/src/services/auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/auth.service.ts#L21)

***

### getAccessToken()

> **getAccessToken**(`user`): `Promise`\<`string`\>

#### Parameters

• **user**: [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/auth/src/services/local-auth.service.ts:23](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/local-auth.service.ts#L23)

***

### getApplicationUser()

> **getApplicationUser**(`token`): `Promise`\<`null` \| `UserType`\>

#### Parameters

• **token**: `JwtPayload`

#### Returns

`Promise`\<`null` \| `UserType`\>

#### Overrides

`AuthService.getApplicationUser`

#### Defined in

[packages/auth/src/services/local-auth.service.ts:35](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/local-auth.service.ts#L35)

***

### isBlackListed()

> **isBlackListed**(`jwtPayload`): `boolean`

#### Parameters

• **jwtPayload**: `JwtPayload`

#### Returns

`boolean`

#### Inherited from

`AuthService.isBlackListed`

#### Defined in

[packages/auth/src/services/auth.service.ts:34](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/auth.service.ts#L34)

***

### isValid()

> **isValid**(`jwtPayload`): `boolean`

#### Parameters

• **jwtPayload**: `JwtPayload`

#### Returns

`boolean`

#### Inherited from

`AuthService.isValid`

#### Defined in

[packages/auth/src/services/auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/auth.service.ts#L25)

***

### validateUser()

> **validateUser**(`username`, `password`): `Promise`\<`null` \| `UserType`\>

#### Parameters

• **username**: `string`

• **password**: `string`

#### Returns

`Promise`\<`null` \| `UserType`\>

#### Defined in

[packages/auth/src/services/local-auth.service.ts:19](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/local-auth.service.ts#L19)

***

### userDataChanged()

> `protected` `static` **userDataChanged**(`user`, `token`): `boolean`

#### Parameters

• **user**: [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

• **token**: `JwtPayload`

#### Returns

`boolean`

#### Inherited from

`AuthService.userDataChanged`

#### Defined in

[packages/auth/src/services/auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/auth/src/services/auth.service.ts#L12)
