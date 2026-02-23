[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / KeycloakAuthModule

# Class: KeycloakAuthModule

Defined in: [packages/auth/src/modules/keycloak-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/69af250ed7669ade619e4b1903a70f035e508c7b/packages/auth/src/modules/keycloak-auth.module.ts#L17)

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

> `static` **forRootAsync**(`asyncOptions`, `provideControllers`): `DynamicModule`

Defined in: [packages/auth/src/modules/keycloak-auth.module.ts:18](https://github.com/sclable/nestjs-libs/blob/69af250ed7669ade619e4b1903a70f035e508c7b/packages/auth/src/modules/keycloak-auth.module.ts#L18)

#### Parameters

##### asyncOptions

`AsyncProvider`\<`AuthModuleOptions`\>

##### provideControllers

`boolean` = `true`

#### Returns

`DynamicModule`

***

### getUserServiceProvider()

> `protected` `static` **getUserServiceProvider**(): `Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

Defined in: [packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/69af250ed7669ade619e4b1903a70f035e508c7b/packages/auth/src/modules/auth.module.ts#L9)

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

#### Inherited from

`AuthModule.getUserServiceProvider`
