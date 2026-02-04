[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AsyncProvider

# Interface: AsyncProvider\<T\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:7](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/interfaces/async-provider.ts#L7)

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Type Parameters

### T

`T`

## Properties

### inject?

> `optional` **inject**: `any`[]

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:9](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/interfaces/async-provider.ts#L9)

***

### useClass?

> `optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:10](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/interfaces/async-provider.ts#L10)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:11](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/interfaces/async-provider.ts#L11)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => `T` \| `Promise`\<`T`\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:13](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/interfaces/async-provider.ts#L13)

#### Parameters

##### args

...`any`[]

#### Returns

`T` \| `Promise`\<`T`\>
