[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / KeycloakGuard

# Class: KeycloakGuard

## Extends

- `IAuthGuard`

## Constructors

### new KeycloakGuard()

> **new KeycloakGuard**(`reflector`): [`KeycloakGuard`](../wiki/auth.Class.KeycloakGuard)

#### Parameters

• **reflector**: `Reflector`

#### Returns

[`KeycloakGuard`](../wiki/auth.Class.KeycloakGuard)

#### Overrides

`AuthGuard('keycloak').constructor`

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/guards/keycloak.guard.ts#L9)

## Methods

### canActivate()

> **canActivate**(`context`): `boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

#### Parameters

• **context**: `ExecutionContext`

Current execution context. Provides access to details about
the current request pipeline.

#### Returns

`boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Value indicating whether or not the current request is allowed to
proceed.

#### Overrides

`AuthGuard('keycloak').canActivate`

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/auth/src/guards/keycloak.guard.ts#L12)
