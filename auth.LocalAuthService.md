# Class: LocalAuthService\<UserType\>

[auth](../wiki/auth).LocalAuthService

## Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

## Hierarchy

- `AuthService`\<`UserType`\>

  ↳ **`LocalAuthService`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.LocalAuthService#constructor)

### Properties

- [jwtService](../wiki/auth.LocalAuthService#jwtservice)
- [userService](../wiki/auth.LocalAuthService#userservice)

### Methods

- [addToBlacklist](../wiki/auth.LocalAuthService#addtoblacklist)
- [decodeAuthorizationHeaderToken](../wiki/auth.LocalAuthService#decodeauthorizationheadertoken)
- [getAccessToken](../wiki/auth.LocalAuthService#getaccesstoken)
- [getApplicationUser](../wiki/auth.LocalAuthService#getapplicationuser)
- [isBlackListed](../wiki/auth.LocalAuthService#isblacklisted)
- [isValid](../wiki/auth.LocalAuthService#isvalid)
- [validateUser](../wiki/auth.LocalAuthService#validateuser)
- [userDataChanged](../wiki/auth.LocalAuthService#userdatachanged)

## Constructors

### constructor

• **new LocalAuthService**\<`UserType`\>(`userService`, `jwtService`): [`LocalAuthService`](../wiki/auth.LocalAuthService)\<`UserType`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `userService` | [`UserServiceContract`](../wiki/auth.UserServiceContract)\<`UserType`\> |
| `jwtService` | `JwtService` |

#### Returns

[`LocalAuthService`](../wiki/auth.LocalAuthService)\<`UserType`\>

#### Overrides

AuthService\&lt;UserType\&gt;.constructor

#### Defined in

[packages/auth/src/services/local-auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/local-auth.service.ts#L12)

## Properties

### jwtService

• `Protected` `Readonly` **jwtService**: `JwtService`

#### Inherited from

AuthService.jwtService

#### Defined in

[packages/auth/src/services/local-auth.service.ts:14](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/local-auth.service.ts#L14)

___

### userService

• `Private` `Readonly` **userService**: [`UserServiceContract`](../wiki/auth.UserServiceContract)\<`UserType`\>

#### Defined in

[packages/auth/src/services/local-auth.service.ts:13](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/local-auth.service.ts#L13)

## Methods

### addToBlacklist

▸ **addToBlacklist**(`jwtPayload`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jwtPayload` | `JwtPayload` |

#### Returns

`void`

#### Inherited from

AuthService.addToBlacklist

#### Defined in

[packages/auth/src/services/auth.service.ts:38](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/auth.service.ts#L38)

___

### decodeAuthorizationHeaderToken

▸ **decodeAuthorizationHeaderToken**(`headerToken`): `JwtPayload`

#### Parameters

| Name | Type |
| :------ | :------ |
| `headerToken` | `string` |

#### Returns

`JwtPayload`

#### Inherited from

AuthService.decodeAuthorizationHeaderToken

#### Defined in

[packages/auth/src/services/auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/auth.service.ts#L21)

___

### getAccessToken

▸ **getAccessToken**(`user`): `Promise`\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `user` | [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/auth/src/services/local-auth.service.ts:23](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/local-auth.service.ts#L23)

___

### getApplicationUser

▸ **getApplicationUser**(`token`): `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `token` | `JwtPayload` |

#### Returns

`Promise`\<``null`` \| `UserType`\>

#### Overrides

AuthService.getApplicationUser

#### Defined in

[packages/auth/src/services/local-auth.service.ts:35](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/local-auth.service.ts#L35)

___

### isBlackListed

▸ **isBlackListed**(`jwtPayload`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jwtPayload` | `JwtPayload` |

#### Returns

`boolean`

#### Inherited from

AuthService.isBlackListed

#### Defined in

[packages/auth/src/services/auth.service.ts:34](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/auth.service.ts#L34)

___

### isValid

▸ **isValid**(`jwtPayload`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `jwtPayload` | `JwtPayload` |

#### Returns

`boolean`

#### Inherited from

AuthService.isValid

#### Defined in

[packages/auth/src/services/auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/auth.service.ts#L25)

___

### validateUser

▸ **validateUser**(`username`, `password`): `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `username` | `string` |
| `password` | `string` |

#### Returns

`Promise`\<``null`` \| `UserType`\>

#### Defined in

[packages/auth/src/services/local-auth.service.ts:19](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/local-auth.service.ts#L19)

___

### userDataChanged

▸ **userDataChanged**(`user`, `token`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `user` | [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |
| `token` | `JwtPayload` |

#### Returns

`boolean`

#### Inherited from

AuthService.userDataChanged

#### Defined in

[packages/auth/src/services/auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/services/auth.service.ts#L12)
