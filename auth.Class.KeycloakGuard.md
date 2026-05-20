[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / KeycloakGuard

# Class: KeycloakGuard

Defined in: [packages/auth/src/guards/keycloak.guard.ts:8](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/guards/keycloak.guard.ts#L8)

## Extends

- `IAuthGuard`

## Constructors

### Constructor

> **new KeycloakGuard**(`reflector`): `KeycloakGuard`

Defined in: [packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/guards/keycloak.guard.ts#L9)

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

Defined in: [packages/auth/src/guards/keycloak.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/auth/src/guards/keycloak.guard.ts#L12)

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
