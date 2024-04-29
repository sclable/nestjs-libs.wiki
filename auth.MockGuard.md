# Class: MockGuard

[auth](../wiki/auth).MockGuard

## Hierarchy

- `IAuthGuard`

  ↳ **`MockGuard`**

## Table of contents

### Constructors

- [constructor](../wiki/auth.MockGuard#constructor)

### Methods

- [canActivate](../wiki/auth.MockGuard#canactivate)

## Constructors

### constructor

• **new MockGuard**(`...args`): [`MockGuard`](../wiki/auth.MockGuard)

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

[`MockGuard`](../wiki/auth.MockGuard)

#### Inherited from

AuthGuard('mock').constructor

#### Defined in

node_modules/@nestjs/passport/dist/interfaces/type.interface.d.ts:2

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

AuthGuard(&#x27;mock&#x27;).canActivate

#### Defined in

[packages/auth/src/guards/mock.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/auth/src/guards/mock.guard.ts#L6)
