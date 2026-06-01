[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / KeycloakAuthModule

# Class: KeycloakAuthModule

Defined in: [packages/auth/src/modules/keycloak-auth.module.ts:17](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/auth/src/modules/keycloak-auth.module.ts#L17)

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

Defined in: [packages/auth/src/modules/keycloak-auth.module.ts:18](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/auth/src/modules/keycloak-auth.module.ts#L18)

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

Defined in: [packages/auth/src/modules/auth.module.ts:9](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/auth/src/modules/auth.module.ts#L9)

#### Returns

`Provider`\<[`UserServiceContract`](../wiki/auth.Interface.UserServiceContract)\<[`ApplicationUserContract`](../wiki/auth.Interface.ApplicationUserContract)\>\>

#### Inherited from

`AuthModule.getUserServiceProvider`
