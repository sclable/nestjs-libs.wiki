[@sclable/nestjs-libs](../wiki/Home) / [async-provider](../wiki/async-provider) / AsyncProvider

# Interface: AsyncProvider\<T\>

Defined in: [packages/async-provider/index.ts:9](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/async-provider/index.ts#L9)

ASync provider interface

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Type Parameters

### T

`T`

## Properties

### inject?

> `optional` **inject**: (`string` \| `symbol` \| `Function` \| `Type`\<`any`\> \| `Abstract`\<`any`\>)[]

Defined in: [packages/async-provider/index.ts:11](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/async-provider/index.ts#L11)

***

### useClass?

> `optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/async-provider/index.ts:12](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/async-provider/index.ts#L12)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/async-provider/index.ts:13](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/async-provider/index.ts#L13)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => `T`

Defined in: [packages/async-provider/index.ts:15](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/async-provider/index.ts#L15)

#### Parameters

##### args

...`any`[]

#### Returns

`T`
