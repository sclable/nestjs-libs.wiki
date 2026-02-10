[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / MockGuard

# Class: MockGuard

Defined in: [packages/auth/src/guards/mock.guard.ts:5](https://github.com/sclable/nestjs-libs/blob/2571ed94193e740c8ab35a617cd98e045619728b/packages/auth/src/guards/mock.guard.ts#L5)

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

Defined in: [packages/auth/src/guards/mock.guard.ts:6](https://github.com/sclable/nestjs-libs/blob/2571ed94193e740c8ab35a617cd98e045619728b/packages/auth/src/guards/mock.guard.ts#L6)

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
