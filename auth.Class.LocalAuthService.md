[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / LocalAuthService

# Class: LocalAuthService\<UserType\>

Defined in: [packages/auth/src/services/local-auth.service.ts:9](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/local-auth.service.ts#L9)

## Extends

- `AuthService`\<`UserType`\>

## Type Parameters

### UserType

`UserType` *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Constructors

### Constructor

> **new LocalAuthService**\<`UserType`\>(`userService`, `jwtService`): `LocalAuthService`\<`UserType`\>

Defined in: [packages/auth/src/services/local-auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/local-auth.service.ts#L12)

#### Parameters

##### userService

[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<`UserType`\>

##### jwtService

`JwtService`

#### Returns

`LocalAuthService`\<`UserType`\>

#### Overrides

`AuthService<UserType>.constructor`

## Properties

### jwtService

> `protected` `readonly` **jwtService**: `JwtService`

Defined in: [packages/auth/src/services/local-auth.service.ts:14](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/local-auth.service.ts#L14)

#### Inherited from

`AuthService.jwtService`

## Methods

### addToBlacklist()

> **addToBlacklist**(`jwtPayload`): `void`

Defined in: [packages/auth/src/services/auth.service.ts:38](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/auth.service.ts#L38)

#### Parameters

##### jwtPayload

`JwtPayload`

#### Returns

`void`

#### Inherited from

`AuthService.addToBlacklist`

***

### decodeAuthorizationHeaderToken()

> **decodeAuthorizationHeaderToken**(`headerToken`): `JwtPayload`

Defined in: [packages/auth/src/services/auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/auth.service.ts#L21)

#### Parameters

##### headerToken

`string`

#### Returns

`JwtPayload`

#### Inherited from

`AuthService.decodeAuthorizationHeaderToken`

***

### getAccessToken()

> **getAccessToken**(`user`): `Promise`\<`string`\>

Defined in: [packages/auth/src/services/local-auth.service.ts:23](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/local-auth.service.ts#L23)

#### Parameters

##### user

[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

#### Returns

`Promise`\<`string`\>

***

### getApplicationUser()

> **getApplicationUser**(`token`): `Promise`\<`UserType` \| `null`\>

Defined in: [packages/auth/src/services/local-auth.service.ts:35](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/local-auth.service.ts#L35)

#### Parameters

##### token

`JwtPayload`

#### Returns

`Promise`\<`UserType` \| `null`\>

#### Overrides

`AuthService.getApplicationUser`

***

### isBlackListed()

> **isBlackListed**(`jwtPayload`): `boolean`

Defined in: [packages/auth/src/services/auth.service.ts:34](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/auth.service.ts#L34)

#### Parameters

##### jwtPayload

`JwtPayload`

#### Returns

`boolean`

#### Inherited from

`AuthService.isBlackListed`

***

### isValid()

> **isValid**(`jwtPayload`): `boolean`

Defined in: [packages/auth/src/services/auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/auth.service.ts#L25)

#### Parameters

##### jwtPayload

`JwtPayload`

#### Returns

`boolean`

#### Inherited from

`AuthService.isValid`

***

### validateUser()

> **validateUser**(`username`, `password`): `Promise`\<`UserType` \| `null`\>

Defined in: [packages/auth/src/services/local-auth.service.ts:19](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/local-auth.service.ts#L19)

#### Parameters

##### username

`string`

##### password

`string`

#### Returns

`Promise`\<`UserType` \| `null`\>

***

### userDataChanged()

> `protected` `static` **userDataChanged**(`user`, `token`): `boolean`

Defined in: [packages/auth/src/services/auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/services/auth.service.ts#L12)

#### Parameters

##### user

[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

##### token

`JwtPayload`

#### Returns

`boolean`

#### Inherited from

`AuthService.userDataChanged`
