[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / ExternalAuthService

# Class: ExternalAuthService\<UserType\>

## Extends

- `AuthService`\<`UserType`\>

## Type Parameters

• **UserType** *extends* [`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)

## Constructors

### new ExternalAuthService()

> **new ExternalAuthService**\<`UserType`\>(`authProviderService`, `userService`, `jwtService`): [`ExternalAuthService`](../wiki/auth.Class.ExternalAuthService)\<`UserType`\>

#### Parameters

• **authProviderService**: `AuthProviderServiceContract`

• **userService**: [`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<`UserType`\>

• **jwtService**: `JwtService`

#### Returns

[`ExternalAuthService`](../wiki/auth.Class.ExternalAuthService)\<`UserType`\>

#### Overrides

`AuthService<UserType>.constructor`

#### Defined in

[packages/auth/src/services/external-auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/external-auth.service.ts#L21)

## Properties

### jwtService

> `protected` `readonly` **jwtService**: `JwtService`

#### Inherited from

`AuthService.jwtService`

#### Defined in

[packages/auth/src/services/external-auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/external-auth.service.ts#L25)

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

[packages/auth/src/services/auth.service.ts:38](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/auth.service.ts#L38)

***

### createAuthUser()

> **createAuthUser**(`users`): `Promise`\<`number`\>

#### Parameters

• **users**: `CreateAuthProviderUser`[]

#### Returns

`Promise`\<`number`\>

#### Defined in

[packages/auth/src/services/external-auth.service.ts:64](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/external-auth.service.ts#L64)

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

[packages/auth/src/services/auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/auth.service.ts#L21)

***

### getApplicationUser()

> **getApplicationUser**(`token`, `createIfNotExists`, `updateIfChanged`): `Promise`\<`null` \| `UserType`\>

#### Parameters

• **token**: `JwtPayload`

• **createIfNotExists**: `boolean` = `true`

• **updateIfChanged**: `boolean` = `true`

#### Returns

`Promise`\<`null` \| `UserType`\>

#### Overrides

`AuthService.getApplicationUser`

#### Defined in

[packages/auth/src/services/external-auth.service.ts:30](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/external-auth.service.ts#L30)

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

[packages/auth/src/services/auth.service.ts:34](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/auth.service.ts#L34)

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

[packages/auth/src/services/auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/auth.service.ts#L25)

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

[packages/auth/src/services/auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/services/auth.service.ts#L12)
