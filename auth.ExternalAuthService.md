# Class: ExternalAuthService\<UserType\>

[auth](../wiki/auth).ExternalAuthService

## Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

## Hierarchy

- `AuthService`\<`UserType`\>

  ↳ **`ExternalAuthService`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.ExternalAuthService#constructor)

### Properties

- [authProviderService](../wiki/auth.ExternalAuthService#authproviderservice)
- [jwtService](../wiki/auth.ExternalAuthService#jwtservice)
- [logger](../wiki/auth.ExternalAuthService#logger)
- [updateLock](../wiki/auth.ExternalAuthService#updatelock)
- [userService](../wiki/auth.ExternalAuthService#userservice)

### Methods

- [addToBlacklist](../wiki/auth.ExternalAuthService#addtoblacklist)
- [createApplicationUser](../wiki/auth.ExternalAuthService#createapplicationuser)
- [createAuthUser](../wiki/auth.ExternalAuthService#createauthuser)
- [decodeAuthorizationHeaderToken](../wiki/auth.ExternalAuthService#decodeauthorizationheadertoken)
- [getApplicationUser](../wiki/auth.ExternalAuthService#getapplicationuser)
- [isBlackListed](../wiki/auth.ExternalAuthService#isblacklisted)
- [isValid](../wiki/auth.ExternalAuthService#isvalid)
- [updateApplicationUser](../wiki/auth.ExternalAuthService#updateapplicationuser)
- [userDataChanged](../wiki/auth.ExternalAuthService#userdatachanged)

## Constructors

### constructor

• **new ExternalAuthService**\<`UserType`\>(`authProviderService`, `userService`, `jwtService`): [`ExternalAuthService`](../wiki/auth.ExternalAuthService)\<`UserType`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `UserType` | extends [`ApplicationUserContract`](../wiki/auth.ApplicationUserContract) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `authProviderService` | `AuthProviderServiceContract` |
| `userService` | [`UserServiceContract`](../wiki/auth.UserServiceContract)\<`UserType`\> |
| `jwtService` | `JwtService` |

#### Returns

[`ExternalAuthService`](../wiki/auth.ExternalAuthService)\<`UserType`\>

#### Overrides

AuthService\&lt;UserType\&gt;.constructor

#### Defined in

[packages/auth/src/services/external-auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L21)

## Properties

### authProviderService

• `Private` `Readonly` **authProviderService**: `AuthProviderServiceContract`

#### Defined in

[packages/auth/src/services/external-auth.service.ts:23](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L23)

___

### jwtService

• `Protected` `Readonly` **jwtService**: `JwtService`

#### Inherited from

AuthService.jwtService

#### Defined in

[packages/auth/src/services/external-auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L25)

___

### logger

• `Private` `Readonly` **logger**: `Logger`

#### Defined in

[packages/auth/src/services/external-auth.service.ts:19](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L19)

___

### updateLock

• `Private` **updateLock**: `string`[] = `[]`

#### Defined in

[packages/auth/src/services/external-auth.service.ts:18](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L18)

___

### userService

• `Private` `Readonly` **userService**: [`UserServiceContract`](../wiki/auth.UserServiceContract)\<`UserType`\>

#### Defined in

[packages/auth/src/services/external-auth.service.ts:24](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L24)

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

[packages/auth/src/services/auth.service.ts:38](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/auth.service.ts#L38)

___

### createApplicationUser

▸ **createApplicationUser**(`externalId`): `Promise`\<``null`` \| `UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalId` | `UserID` |

#### Returns

`Promise`\<``null`` \| `UserID`\>

#### Defined in

[packages/auth/src/services/external-auth.service.ts:68](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L68)

___

### createAuthUser

▸ **createAuthUser**(`users`): `Promise`\<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `users` | `CreateAuthProviderUser`[] |

#### Returns

`Promise`\<`number`\>

#### Defined in

[packages/auth/src/services/external-auth.service.ts:64](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L64)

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

[packages/auth/src/services/auth.service.ts:21](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/auth.service.ts#L21)

___

### getApplicationUser

▸ **getApplicationUser**(`token`, `createIfNotExists?`, `updateIfChanged?`): `Promise`\<``null`` \| `UserType`\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `token` | `JwtPayload` | `undefined` |
| `createIfNotExists` | `boolean` | `true` |
| `updateIfChanged` | `boolean` | `true` |

#### Returns

`Promise`\<``null`` \| `UserType`\>

#### Overrides

AuthService.getApplicationUser

#### Defined in

[packages/auth/src/services/external-auth.service.ts:30](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L30)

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

[packages/auth/src/services/auth.service.ts:34](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/auth.service.ts#L34)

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

[packages/auth/src/services/auth.service.ts:25](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/auth.service.ts#L25)

___

### updateApplicationUser

▸ **updateApplicationUser**(`externalId`, `user`): `Promise`\<``null`` \| `UserID`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalId` | `UserID` |
| `user` | `UserType` |

#### Returns

`Promise`\<``null`` \| `UserID`\>

#### Defined in

[packages/auth/src/services/external-auth.service.ts:89](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/external-auth.service.ts#L89)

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

[packages/auth/src/services/auth.service.ts:12](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/services/auth.service.ts#L12)
