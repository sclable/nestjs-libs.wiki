# Class: KeycloakAuthModule

[auth](../wiki/auth).KeycloakAuthModule

## Hierarchy

- `AuthModule`

  ↳ **`KeycloakAuthModule`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.KeycloakAuthModule#constructor-1)

### Methods

- [forRootAsync](../wiki/auth.KeycloakAuthModule#forrootasync-1)
- [getUserServiceProvider](../wiki/auth.KeycloakAuthModule#getuserserviceprovider-1)

## Constructors

### constructor

• **new KeycloakAuthModule**()

#### Inherited from

AuthModule.constructor

## Methods

### forRootAsync

▸ `Static` **forRootAsync**(`asyncOptions`, `provideControllers?`): `DynamicModule`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `asyncOptions` | `AsyncProvider`<`AuthModuleOptions`\> | `undefined` |
| `provideControllers` | `boolean` | `true` |

#### Returns

`DynamicModule`

#### Defined in

[packages/auth/src/modules/keycloak-auth.module.ts:18](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/modules/keycloak-auth.module.ts#L18)

___

### getUserServiceProvider

▸ `Static` `Protected` **getUserServiceProvider**(): `Provider`<[`UserServiceContract`](../wiki/auth.UserServiceContract)<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Returns

`Provider`<[`UserServiceContract`](../wiki/auth.UserServiceContract)<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Inherited from

AuthModule.getUserServiceProvider

#### Defined in

[packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/modules/auth.module.ts#L9)
