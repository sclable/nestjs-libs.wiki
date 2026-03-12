[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AsyncProvider

# Interface: AsyncProvider\<T\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:7](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/interfaces/async-provider.ts#L7)

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Type Parameters

### T

`T`

## Properties

### inject?

> `optional` **inject**: `any`[]

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:9](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/interfaces/async-provider.ts#L9)

***

### useClass?

> `optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:10](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/interfaces/async-provider.ts#L10)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.Interface.AsyncProviderFactory)\<`T`\>\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:11](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/interfaces/async-provider.ts#L11)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => `T` \| `Promise`\<`T`\>

Defined in: [packages/es-cqrs/src/interfaces/async-provider.ts:13](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/interfaces/async-provider.ts#L13)

#### Parameters

##### args

...`any`[]

#### Returns

`T` \| `Promise`\<`T`\>
