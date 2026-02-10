[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / LocalGuard

# Class: LocalGuard

Defined in: [packages/auth/src/guards/local.guard.ts:5](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/auth/src/guards/local.guard.ts#L5)

## Extends

- `IAuthGuard`

## Constructors

### Constructor

> **new LocalGuard**(...`args`): `LocalGuard`

Defined in: node\_modules/@nestjs/passport/dist/interfaces/type.interface.d.ts:2

#### Parameters

##### args

...`any`[]

#### Returns

`LocalGuard`

#### Inherited from

`AuthGuard('local').constructor`

## Methods

### canActivate()

> **canActivate**(`context`): `boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Defined in: [packages/auth/src/guards/local.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/auth/src/guards/local.guard.ts#L6)

#### Parameters

##### context

`ExecutionContext`

Current execution context. Provides access to details about
the current request pipeline.

#### Returns

`boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Value indicating whether or not the current request is allowed to
proceed.

#### Overrides

`AuthGuard('local').canActivate`
