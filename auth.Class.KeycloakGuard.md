[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / KeycloakGuard

# Class: KeycloakGuard

Defined in: [packages/auth/src/guards/keycloak.guard.ts:8](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/auth/src/guards/keycloak.guard.ts#L8)

## Extends

- `IAuthGuard`

## Constructors

### Constructor

> **new KeycloakGuard**(`reflector`): `KeycloakGuard`

Defined in: [packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/auth/src/guards/keycloak.guard.ts#L9)

#### Parameters

##### reflector

`Reflector`

#### Returns

`KeycloakGuard`

#### Overrides

`AuthGuard('keycloak').constructor`

## Methods

### canActivate()

> **canActivate**(`context`): `boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Defined in: [packages/auth/src/guards/keycloak.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/auth/src/guards/keycloak.guard.ts#L12)

#### Parameters

##### context

`ExecutionContext`

Current execution context. Provides access to details about
the current request pipeline.

#### Returns

`boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Value indicating whether or not the current request is allowed to
proceed.

#### Overrides

`AuthGuard('keycloak').canActivate`
