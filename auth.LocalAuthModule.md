# Class: LocalAuthModule

[auth](../wiki/auth).LocalAuthModule

## Hierarchy

- `AuthModule`

  ↳ **`LocalAuthModule`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.LocalAuthModule#constructor)

### Methods

- [forRootAsync](../wiki/auth.LocalAuthModule#forrootasync)
- [getUserServiceProvider](../wiki/auth.LocalAuthModule#getuserserviceprovider)

## Constructors

### constructor

• **new LocalAuthModule**(): [`LocalAuthModule`](../wiki/auth.LocalAuthModule)

#### Returns

[`LocalAuthModule`](../wiki/auth.LocalAuthModule)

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

[packages/auth/src/modules/local-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/modules/local-auth.module.ts#L17)

___

### getUserServiceProvider

▸ **getUserServiceProvider**(): `Provider`\<[`UserServiceContract`](../wiki/auth.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.ApplicationUserContract)\>\>

#### Inherited from

AuthModule.getUserServiceProvider

#### Defined in

[packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/modules/auth.module.ts#L9)
