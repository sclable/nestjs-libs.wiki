[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / MockGuard

# Class: MockGuard

## Extends

- `IAuthGuard`

## Constructors

### new MockGuard()

> **new MockGuard**(...`args`): [`MockGuard`](../wiki/auth.Class.MockGuard)

#### Parameters

• ...**args**: `any`[]

#### Returns

[`MockGuard`](../wiki/auth.Class.MockGuard)

#### Inherited from

`AuthGuard('mock').constructor`

#### Defined in

node\_modules/@nestjs/passport/dist/interfaces/type.interface.d.ts:2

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

`AuthGuard('mock').canActivate`

#### Defined in

[packages/auth/src/guards/mock.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/auth/src/guards/mock.guard.ts#L6)
