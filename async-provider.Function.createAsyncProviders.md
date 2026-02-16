[@sclable/nestjs-libs](../wiki/Home) / [async-provider](../wiki/async-provider) / createAsyncProviders

# Function: createAsyncProviders()

> **createAsyncProviders**\<`T`\>(`provider`, `token`): `Provider`[]

Defined in: [packages/async-provider/index.ts:56](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/async-provider/index.ts#L56)

Creates an async provider

It returns an array of providers because for the `useClass` method an additional provider need to be created

## Type Parameters

### T

`T`

type of the object provided by this provider

## Parameters

### provider

[`AsyncProvider`](../wiki/async-provider.Interface.AsyncProvider)\<`T`\>

an async provider

### token

`string`

token for the provider (use this token with the `@Inject(<token>)` decorator)

## Returns

`Provider`[]
