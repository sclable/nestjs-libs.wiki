# Module: es-cqrs

## Table of contents

### Classes

- [Aggregate](../wiki/es-cqrs.Aggregate)
- [AggregateNotFoundException](../wiki/es-cqrs.AggregateNotFoundException)
- [DefaultEvent](../wiki/es-cqrs.DefaultEvent)
- [ESCQRSModule](../wiki/es-cqrs.ESCQRSModule)
- [EventBus](../wiki/es-cqrs.EventBus)
- [EventStoreException](../wiki/es-cqrs.EventStoreException)
- [InmemoryEventStore](../wiki/es-cqrs.InmemoryEventStore)
- [ReplayFinished](../wiki/es-cqrs.ReplayFinished)
- [ReplayService](../wiki/es-cqrs.ReplayService)
- [Repository](../wiki/es-cqrs.Repository)
- [RevisionConflictException](../wiki/es-cqrs.RevisionConflictException)

### Interfaces

- [AsyncProvider](../wiki/es-cqrs.AsyncProvider)
- [AsyncProviderFactory](../wiki/es-cqrs.AsyncProviderFactory)
- [CustomEventOptions](../wiki/es-cqrs.CustomEventOptions)
- [Event](../wiki/es-cqrs.Event)
- [EventStoreAsyncOptions](../wiki/es-cqrs.EventStoreAsyncOptions)
- [EventStoreOptions](../wiki/es-cqrs.EventStoreOptions)
- [EventStoreOptionsFactory](../wiki/es-cqrs.EventStoreOptionsFactory)
- [EventStoreProvider](../wiki/es-cqrs.EventStoreProvider)
- [EventStoreProviderFactory](../wiki/es-cqrs.EventStoreProviderFactory)
- [ReplayOptions](../wiki/es-cqrs.ReplayOptions)

### Type Aliases

- [AggregateConstructor](../wiki/es-cqrs#aggregateconstructor)
- [Command](../wiki/es-cqrs#command)
- [EventConstructor](../wiki/es-cqrs#eventconstructor)

### Variables

- [InmemoryEventStoreProvider](../wiki/es-cqrs#inmemoryeventstoreprovider)

### Functions

- [EventSourcableAggregate](../wiki/es-cqrs#eventsourcableaggregate)
- [InjectRepository](../wiki/es-cqrs#injectrepository)
- [createAsyncProvider](../wiki/es-cqrs#createasyncprovider)
- [createAsyncProviders](../wiki/es-cqrs#createasyncproviders)

## Type Aliases

### AggregateConstructor

Ƭ **AggregateConstructor**<`T`\>: (`id`: `string`, `userId`: `string`) => `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate) |

#### Type declaration

• (`id`, `userId`)

##### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `userId` | `string` |

#### Defined in

[packages/es-cqrs/src/aggregate.ts:94](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L94)

___

### Command

Ƭ **Command**: `INestCommand`

#### Defined in

[packages/es-cqrs/src/interfaces/command.ts:43](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/interfaces/command.ts#L43)

___

### EventConstructor

Ƭ **EventConstructor**: (`aggregateId`: `string`, `aggregateType`: `string`, `revision`: `number`, `createdAt`: `Date`, `userId`: `string`, `data`: `any`, `customOptions?`: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)) => [`Event`](../wiki/es-cqrs.Event)

#### Type declaration

• (`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`)

##### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `aggregateType` | `string` |
| `revision` | `number` |
| `createdAt` | `Date` |
| `userId` | `string` |
| `data` | `any` |
| `customOptions?` | [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions) |

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:109](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/interfaces/event.ts#L109)

## Variables

### InmemoryEventStoreProvider

• `Const` **InmemoryEventStoreProvider**: [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\>

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:98](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L98)

## Functions

### EventSourcableAggregate

▸ **EventSourcableAggregate**(...`events`): `ClassDecorator`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...events` | [`EventConstructor`](../wiki/es-cqrs#eventconstructor)[] |

#### Returns

`ClassDecorator`

#### Defined in

[packages/es-cqrs/src/decorators/event-sourcable-aggregate.decorator.ts:7](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/decorators/event-sourcable-aggregate.decorator.ts#L7)

___

### InjectRepository

▸ **InjectRepository**<`T`\>(`aggregate`): (`target`: `object`, `key`: `string` \| `symbol`, `index?`: `number`) => `void`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate)<`T`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | [`AggregateConstructor`](../wiki/es-cqrs#aggregateconstructor)<`T`\> |

#### Returns

`fn`

▸ (`target`, `key`, `index?`): `void`

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `object` |
| `key` | `string` \| `symbol` |
| `index?` | `number` |

##### Returns

`void`

#### Defined in

[packages/es-cqrs/src/decorators/inject-repository.decorator.ts:9](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/decorators/inject-repository.decorator.ts#L9)

___

### createAsyncProvider

▸ **createAsyncProvider**<`T`\>(`provider`, `token`): `Provider`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<`T`\> |
| `token` | `string` |

#### Returns

`Provider`

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:16](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/interfaces/async-provider.ts#L16)

___

### createAsyncProviders

▸ **createAsyncProviders**<`T`\>(`provider`, `token`): `Provider`[]

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<`T`\> |
| `token` | `string` |

#### Returns

`Provider`[]

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:46](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/interfaces/async-provider.ts#L46)
