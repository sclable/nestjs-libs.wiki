# Class: ESCQRSModule

[es-cqrs](../wiki/es-cqrs).ESCQRSModule

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.ESCQRSModule#constructor)

### Methods

- [forFeature](../wiki/es-cqrs.ESCQRSModule#forfeature)
- [forRoot](../wiki/es-cqrs.ESCQRSModule#forroot)
- [forRootAsync](../wiki/es-cqrs.ESCQRSModule#forrootasync)

## Constructors

### constructor

• **new ESCQRSModule**()

## Methods

### forFeature

▸ `Static` **forFeature**<`T`\>(`aggregates`): `DynamicModule`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate)<`T`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregates` | [`AggregateConstructor`](../wiki/es-cqrs#aggregateconstructor)<`T`\>[] |

#### Returns

`DynamicModule`

#### Defined in

[packages/es-cqrs/src/es-cqrs.module.ts:143](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/es-cqrs.module.ts#L143)

___

### forRoot

▸ `Static` **forRoot**(`options`, `eventStoreProvider?`): `DynamicModule`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) | `undefined` |
| `eventStoreProvider` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\> | `InmemoryEventStoreProvider` |

#### Returns

`DynamicModule`

#### Defined in

[packages/es-cqrs/src/es-cqrs.module.ts:123](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/es-cqrs.module.ts#L123)

___

### forRootAsync

▸ `Static` **forRootAsync**(`options`, `eventStoreProvider?`): `DynamicModule`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `options` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\> | `undefined` |
| `eventStoreProvider` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\> | `InmemoryEventStoreProvider` |

#### Returns

`DynamicModule`

#### Defined in

[packages/es-cqrs/src/es-cqrs.module.ts:133](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/es-cqrs.module.ts#L133)
