[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / MockGuard

# Class: MockGuard

Defined in: [packages/auth/src/guards/mock.guard.ts:5](https://github.com/sclable/nestjs-libs/blob/5342c1b3d78d75f218fd420b1a753a23f149c11f/packages/auth/src/guards/mock.guard.ts#L5)

## Extends

- `IAuthGuard`

## Constructors

### Constructor

> **new MockGuard**(...`args`): `MockGuard`

Defined in: node\_modules/@nestjs/passport/dist/interfaces/type.interface.d.ts:2

#### Parameters

##### args

...`any`[]

#### Returns

`MockGuard`

#### Inherited from

`AuthGuard('mock').constructor`

## Methods

### canActivate()

> **canActivate**(`context`): `boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Defined in: [packages/auth/src/guards/mock.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/5342c1b3d78d75f218fd420b1a753a23f149c11f/packages/auth/src/guards/mock.guard.ts#L6)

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

`AuthGuard('mock').canActivate`
