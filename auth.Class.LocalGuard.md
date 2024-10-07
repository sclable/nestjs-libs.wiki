[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / LocalGuard

# Class: LocalGuard

## Extends

- `IAuthGuard`

## Constructors

### new LocalGuard()

> **new LocalGuard**(...`args`): [`LocalGuard`](../wiki/auth.Class.LocalGuard)

#### Parameters

• ...**args**: `any`[]

#### Returns

[`LocalGuard`](../wiki/auth.Class.LocalGuard)

#### Inherited from

`AuthGuard('local').constructor`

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

`AuthGuard('local').canActivate`

#### Defined in

[packages/auth/src/guards/local.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/auth/src/guards/local.guard.ts#L6)
