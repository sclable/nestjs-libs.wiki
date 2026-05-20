[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / JwtGuard

# Class: JwtGuard

Defined in: [packages/auth/src/guards/jwt.guard.ts:9](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/auth/src/guards/jwt.guard.ts#L9)

## Extends

- `IAuthGuard`

## Constructors

### Constructor

> **new JwtGuard**(`reflector`, `localGuard`): `JwtGuard`

Defined in: [packages/auth/src/guards/jwt.guard.ts:10](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/auth/src/guards/jwt.guard.ts#L10)

#### Parameters

##### reflector

`Reflector`

##### localGuard

[`LocalGuard`](../wiki/auth.Class.LocalGuard)

#### Returns

`JwtGuard`

#### Overrides

`AuthGuard('jwt').constructor`

## Methods

### canActivate()

> **canActivate**(`context`): `boolean` \| `Promise`\<`boolean`\> \| `Observable`\<`boolean`\>

Defined in: [packages/auth/src/guards/jwt.guard.ts:16](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/auth/src/guards/jwt.guard.ts#L16)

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

`AuthGuard('jwt').canActivate`
