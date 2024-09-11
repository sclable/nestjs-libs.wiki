[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AsyncProvider

# Interface: AsyncProvider\<T\>

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Type Parameters

• **T**

## Properties

### inject?

> `optional` **inject**: `any`[]

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:9](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/interfaces/async-provider.ts#L9)

***

### useClass?

> `optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.Interface.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:10](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/interfaces/async-provider.ts#L10)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.Interface.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:11](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/interfaces/async-provider.ts#L11)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => `T` \| `Promise`\<`T`\>

#### Parameters

• ...**args**: `any`[]

#### Returns

`T` \| `Promise`\<`T`\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:13](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/interfaces/async-provider.ts#L13)
