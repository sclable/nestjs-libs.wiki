[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / LocalAuthModule

# Class: LocalAuthModule

## Extends

- `AuthModule`

## Constructors

### new LocalAuthModule()

> **new LocalAuthModule**(): [`LocalAuthModule`](../wiki/auth.Class.LocalAuthModule)

#### Returns

[`LocalAuthModule`](../wiki/auth.Class.LocalAuthModule)

#### Inherited from

`AuthModule.constructor`

## Methods

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`, `provideControllers`): `DynamicModule`

#### Parameters

• **asyncOptions**: `AsyncProvider`\<`AuthModuleOptions`\>

• **provideControllers**: `boolean` = `true`

#### Returns

`DynamicModule`

#### Defined in

[packages/auth/src/modules/local-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/src/modules/local-auth.module.ts#L17)

***

### getUserServiceProvider()

> `protected` `static` **getUserServiceProvider**(): `Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

#### Inherited from

`AuthModule.getUserServiceProvider`

#### Defined in

[packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/auth/src/modules/auth.module.ts#L9)
