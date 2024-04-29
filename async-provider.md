# Module: async-provider

## Table of contents

### Interfaces

- [AsyncProvider](../wiki/async-provider.AsyncProvider)
- [AsyncProviderFactory](../wiki/async-provider.AsyncProviderFactory)

### Functions

- [createAsyncProviders](../wiki/async-provider#createasyncproviders)

## Functions

### createAsyncProviders

▸ **createAsyncProviders**\<`T`\>(`provider`, `token`): `Provider`[]

Creates an async provider

It returns an array of providers because for the `useClass` method an additional provider need to be created

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `provider` | [`AsyncProvider`](../wiki/async-provider.AsyncProvider)\<`T`\> | an async provider |
| `token` | `string` | token for the provider (use this token with the `@Inject(<token>)` decorator) |

#### Returns

`Provider`[]

**`Typeparam`**

T type of the object provided by this provider

#### Defined in

[packages/async-provider/index.ts:56](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/async-provider/index.ts#L56)
