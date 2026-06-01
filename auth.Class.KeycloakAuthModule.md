[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / KeycloakAuthModule

# Class: KeycloakAuthModule

Defined in: [packages/auth/src/modules/keycloak-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/modules/keycloak-auth.module.ts#L17)

## Extends

- `AuthModule`

## Constructors

### Constructor

> **new KeycloakAuthModule**(): `KeycloakAuthModule`

#### Returns

`KeycloakAuthModule`

#### Inherited from

`AuthModule.constructor`

## Methods

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`, `provideControllers?`): `DynamicModule`

Defined in: [packages/auth/src/modules/keycloak-auth.module.ts:18](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/modules/keycloak-auth.module.ts#L18)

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

Defined in: [packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/auth/src/modules/auth.module.ts#L9)

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

#### Inherited from

`AuthModule.getUserServiceProvider`
