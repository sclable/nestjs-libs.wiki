[@sclable/nestjs-libs](../wiki/Home) / [async-provider](../wiki/async-provider) / createAsyncProviders

# Function: createAsyncProviders()

> **createAsyncProviders**\<`T`\>(`provider`, `token`): `Provider`[]

Creates an async provider

It returns an array of providers because for the `useClass` method an additional provider need to be created

## Type Parameters

• **T**

type of the object provided by this provider

## Parameters

• **provider**: [`AsyncProvider`](../wiki/async-provider.Interface.AsyncProvider)\<`T`\>

an async provider

• **token**: `string`

token for the provider (use this token with the `@Inject(<token>)` decorator)

## Returns

`Provider`[]

## Defined in

[packages/async-provider/index.ts:56](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/async-provider/index.ts#L56)
