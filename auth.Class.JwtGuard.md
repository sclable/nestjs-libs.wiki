[@sclable/nestjs-libs](../wiki/Home) / [auth](../wiki/auth) / JwtGuard

# Class: JwtGuard

## Extends

- `IAuthGuard`

## Constructors

### new JwtGuard()

> **new JwtGuard**(`reflector`, `localGuard`): [`JwtGuard`](../wiki/auth.Class.JwtGuard)

#### Parameters

• **reflector**: `Reflector`

• **localGuard**: [`LocalGuard`](../wiki/auth.Class.LocalGuard)

#### Returns

[`JwtGuard`](../wiki/auth.Class.JwtGuard)

#### Overrides

`AuthGuard('jwt').constructor`

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:10](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/auth/src/guards/jwt.guard.ts#L10)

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

`AuthGuard('jwt').canActivate`

#### Defined in

[packages/auth/src/guards/jwt.guard.ts:16](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/auth/src/guards/jwt.guard.ts#L16)
