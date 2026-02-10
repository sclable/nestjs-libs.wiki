[@sclable/nestjs-libs](../wiki/Home) / [async-provider](../wiki/async-provider) / AsyncProvider

# Interface: AsyncProvider\<T\>

Defined in: [packages/async-provider/index.ts:9](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/async-provider/index.ts#L9)

ASync provider interface

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Type Parameters

### T

`T`

## Properties

### inject?

> `optional` **inject**: (`string` \| `symbol` \| `Function` \| `Type`\<`any`\> \| `Abstract`\<`any`\>)[]

Defined in: [packages/async-provider/index.ts:11](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/async-provider/index.ts#L11)

***

### useClass?

> `optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/async-provider/index.ts:12](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/async-provider/index.ts#L12)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/async-provider/index.ts:13](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/async-provider/index.ts#L13)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => `T`

Defined in: [packages/async-provider/index.ts:15](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/async-provider/index.ts#L15)

#### Parameters

##### args

...`any`[]

#### Returns

`T`
