# Class: KeycloakGuard

[auth](../wiki/auth).KeycloakGuard

## Hierarchy

- `IAuthGuard`

  ↳ **`KeycloakGuard`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.KeycloakGuard#constructor-1)

### Methods

- [canActivate](../wiki/auth.KeycloakGuard#canactivate-1)

## Constructors

### constructor

• **new KeycloakGuard**(`reflector`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reflector` | `Reflector` |

#### Overrides

AuthGuard(&#x27;keycloak&#x27;).constructor

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/auth/src/guards/keycloak.guard.ts#L9)

## Methods

### canActivate

▸ **canActivate**(`context`): `boolean` \| `Promise`<`boolean`\> \| `Observable`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `ExecutionContext` |

#### Returns

`boolean` \| `Promise`<`boolean`\> \| `Observable`<`boolean`\>

#### Overrides

AuthGuard(&#x27;keycloak&#x27;).canActivate

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/auth/src/guards/keycloak.guard.ts#L12)
