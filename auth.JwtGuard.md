# Class: JwtGuard

[auth](../wiki/auth).JwtGuard

## Hierarchy

- `IAuthGuard`

  ↳ **`JwtGuard`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.JwtGuard#constructor-1)

### Methods

- [canActivate](../wiki/auth.JwtGuard#canactivate-1)

## Constructors

### constructor

• **new JwtGuard**(`reflector`, `localGuard`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reflector` | `Reflector` |
| `localGuard` | [`LocalGuard`](../wiki/auth.LocalGuard) |

#### Overrides

AuthGuard(&#x27;jwt&#x27;).constructor

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:10](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/guards/jwt.guard.ts#L10)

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

AuthGuard(&#x27;jwt&#x27;).canActivate

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:16](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/guards/jwt.guard.ts#L16)
