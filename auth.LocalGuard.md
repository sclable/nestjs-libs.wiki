# Class: LocalGuard

[auth](../wiki/auth).LocalGuard

## Hierarchy

- `IAuthGuard`

  ↳ **`LocalGuard`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.LocalGuard#constructor-1)

### Methods

- [canActivate](../wiki/auth.LocalGuard#canactivate-1)

## Constructors

### constructor

• **new LocalGuard**(...`args`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Inherited from

AuthGuard('local').constructor

#### Defined in

node_modules/@nestjs/passport/dist/interfaces/type.interface.d.ts:2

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

AuthGuard(&#x27;local&#x27;).canActivate

#### Defined in

[packages/auth/src/guards/local.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/auth/src/guards/local.guard.ts#L6)
