[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / LocalAuthModule

# Class: LocalAuthModule

Defined in: [packages/auth/src/modules/local-auth.module.ts:16](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/auth/src/modules/local-auth.module.ts#L16)

## Extends

- `AuthModule`

## Constructors

### Constructor

> **new LocalAuthModule**(): `LocalAuthModule`

#### Returns

`LocalAuthModule`

#### Inherited from

`AuthModule.constructor`

## Methods

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`, `provideControllers?`): `DynamicModule`

Defined in: [packages/auth/src/modules/local-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/auth/src/modules/local-auth.module.ts#L17)

#### Parameters

##### asyncOptions

`AsyncProvider`\<`AuthModuleOptions`\>

##### provideControllers?

`boolean` = `true`

#### Returns

`DynamicModule`

***

### getUserServiceProvider()

> `protected` `static` **getUserServiceProvider**(): `Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

Defined in: [packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/auth/src/modules/auth.module.ts#L9)

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

#### Inherited from

`AuthModule.getUserServiceProvider`
