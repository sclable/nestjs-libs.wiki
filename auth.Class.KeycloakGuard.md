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

[packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/guards/keycloak.guard.ts#L9)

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

[packages/auth/src/guards/keycloak.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/auth/src/guards/keycloak.guard.ts#L12)
