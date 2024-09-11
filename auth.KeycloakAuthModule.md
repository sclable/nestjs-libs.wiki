# Class: KeycloakAuthModule

[auth](../wiki/auth).KeycloakAuthModule

## Hierarchy

- `AuthModule`

  ↳ **`KeycloakAuthModule`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.KeycloakAuthModule#constructor)

### Methods

- [forRootAsync](../wiki/auth.KeycloakAuthModule#forrootasync)
- [getUserServiceProvider](../wiki/auth.KeycloakAuthModule#getuserserviceprovider)

## Constructors

### constructor

• **new KeycloakAuthModule**(): [`KeycloakAuthModule`](../wiki/auth.KeycloakAuthModule)

#### Returns

[`KeycloakAuthModule`](../wiki/auth.KeycloakAuthModule)

#### Inherited from

AuthModule.constructor

## Methods

### forRootAsync

▸ **forRootAsync**(`asyncOptions`, `provideControllers?`): `DynamicModule`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `asyncOptions` | `AsyncProvider`\<`AuthModuleOptions`\> | `undefined` |
| `provideControllers` | `boolean` | `true` |

#### Returns

`DynamicModule`

#### Defined in

[packages/auth/src/modules/keycloak-auth.module.ts:18](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/modules/keycloak-auth.module.ts#L18)

___

### getUserServiceProvider

▸ **getUserServiceProvider**(): `Provider`\<[`UserServiceContract`](../wiki/auth.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Inherited from

AuthModule.getUserServiceProvider

#### Defined in

[packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/auth/src/modules/auth.module.ts#L9)
