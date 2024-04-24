# Class: KeycloakGuard

[auth](../wiki/auth).KeycloakGuard

## Hierarchy

- `IAuthGuard`

  ↳ **`KeycloakGuard`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.KeycloakGuard#constructor)

### Properties

- [reflector](../wiki/auth.KeycloakGuard#reflector)

### Methods

- [canActivate](../wiki/auth.KeycloakGuard#canactivate)

## Constructors

### constructor

• **new KeycloakGuard**(`reflector`): [`KeycloakGuard`](../wiki/auth.KeycloakGuard)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reflector` | `Reflector` |

#### Returns

[`KeycloakGuard`](../wiki/auth.KeycloakGuard)

#### Overrides

AuthGuard(&#x27;keycloak&#x27;).constructor

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/guards/keycloak.guard.ts#L9)

## Properties

### reflector

• `Private` `Readonly` **reflector**: `Reflector`

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/guards/keycloak.guard.ts#L9)

## Methods

### canActivate

▸ **canActivate**(`context`): `boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `ExecutionContext` |

#### Returns

`boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

#### Overrides

AuthGuard(&#x27;keycloak&#x27;).canActivate

#### Defined in

[packages/auth/src/guards/keycloak.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/auth/src/guards/keycloak.guard.ts#L12)
