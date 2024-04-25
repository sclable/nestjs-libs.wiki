# Class: JwtGuard

[auth](../wiki/auth).JwtGuard

## Hierarchy

- `IAuthGuard`

  ↳ **`JwtGuard`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.JwtGuard#constructor)

### Properties

- [localGuard](../wiki/auth.JwtGuard#localguard)
- [reflector](../wiki/auth.JwtGuard#reflector)

### Methods

- [canActivate](../wiki/auth.JwtGuard#canactivate)

## Constructors

### constructor

• **new JwtGuard**(`reflector`, `localGuard`): [`JwtGuard`](../wiki/auth.JwtGuard)

#### Parameters

| Name | Type |
| :------ | :------ |
| `reflector` | `Reflector` |
| `localGuard` | [`LocalGuard`](../wiki/auth.LocalGuard) |

#### Returns

[`JwtGuard`](../wiki/auth.JwtGuard)

#### Overrides

AuthGuard(&#x27;jwt&#x27;).constructor

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:10](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/guards/jwt.guard.ts#L10)

## Properties

### localGuard

• `Private` `Readonly` **localGuard**: [`LocalGuard`](../wiki/auth.LocalGuard)

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:12](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/guards/jwt.guard.ts#L12)

___

### reflector

• `Private` `Readonly` **reflector**: `Reflector`

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:11](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/guards/jwt.guard.ts#L11)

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

AuthGuard(&#x27;jwt&#x27;).canActivate

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:16](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/auth/src/guards/jwt.guard.ts#L16)
