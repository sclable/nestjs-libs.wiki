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

[packages/auth/src/guards/mock.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/auth/src/guards/mock.guard.ts#L6)
