# Module: async-provider

## Table of contents

### Interfaces

- [AsyncProvider](../wiki/async-provider.AsyncProvider)
- [AsyncProviderFactory](../wiki/async-provider.AsyncProviderFactory)

### Functions

- [createAsyncProviders](../wiki/async-provider#createasyncproviders-1)

## Functions

### createAsyncProviders

▸ **createAsyncProviders**<`T`\>(`provider`, `token`): `Provider`[]

Creates an async provider

It returns an array of providers because for the `useClass` method an additional provider need to be created

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | type of the object provided by this provider |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `provider` | [`AsyncProvider`](../wiki/async-provider.AsyncProvider)<`T`\> | an async provider |
| `token` | `string` | token for the provider (use this token with the `@Inject(<token>)` decorator) |

#### Returns

`Provider`[]

#### Defined in

[packages/async-provider/index.ts:56](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/async-provider/index.ts#L56)
