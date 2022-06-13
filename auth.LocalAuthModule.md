# Class: LocalAuthModule

[auth](../wiki/auth).LocalAuthModule

## Hierarchy

- `AuthModule`

  ↳ **`LocalAuthModule`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.LocalAuthModule#constructor-1)

### Methods

- [forRootAsync](../wiki/auth.LocalAuthModule#forrootasync-1)
- [getUserServiceProvider](../wiki/auth.LocalAuthModule#getuserserviceprovider-1)

## Constructors

### constructor

• **new LocalAuthModule**()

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

[packages/auth/src/modules/local-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/a46d7e3/packages/auth/src/modules/local-auth.module.ts#L17)

___

### getUserServiceProvider

▸ `Static` `Protected` **getUserServiceProvider**(): `Provider`<[`UserServiceContract`](../wiki/auth.UserServiceContract)<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Returns

`Provider`<[`UserServiceContract`](../wiki/auth.UserServiceContract)<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Inherited from

AuthModule.getUserServiceProvider

#### Defined in

[packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/a46d7e3/packages/auth/src/modules/auth.module.ts#L9)
