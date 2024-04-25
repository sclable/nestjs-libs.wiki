# Class: Repository\<T\>

[es-cqrs](../wiki/es-cqrs).Repository

An aggregate repository is a storage handler for aggregates. It recreates an aggregate every time from the event
store, but to speed things up, it first tries to load up a snapshot of the aggregate. It is also responsible for
persisting the aggregate by saving its events.

**`Typeparam`**

T an [[Aggregate]]

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate) |

## Table of contents

### Properties

- [aggregateType](../wiki/es-cqrs.Repository#aggregatetype)
- [eventStore](../wiki/es-cqrs.Repository#eventstore)
- [publisher](../wiki/es-cqrs.Repository#publisher)

### Methods

- [find](../wiki/es-cqrs.Repository#find)
- [persist](../wiki/es-cqrs.Repository#persist)

## Properties

### aggregateType

• `Private` `Readonly` **aggregateType**: [`AggregateConstructor`](../wiki/es-cqrs#aggregateconstructor)\<`T`\>

#### Defined in

[packages/es-cqrs/src/repository.ts:27](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/es-cqrs/src/repository.ts#L27)

___

### eventStore

• `Private` `Readonly` **eventStore**: [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)

#### Defined in

[packages/es-cqrs/src/repository.ts:29](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/es-cqrs/src/repository.ts#L29)

___

### publisher

• `Private` `Readonly` **publisher**: `EventPublisher`\<[`Event`](../wiki/es-cqrs.Event)\>

#### Defined in

[packages/es-cqrs/src/repository.ts:28](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/es-cqrs/src/repository.ts#L28)

## Methods

### find

▸ **find**(`id`, `userId?`): `Promise`\<`T`\>

Recreate an aggregate from the events

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | aggregate id |
| `userId?` | `string` | user id for subsequent operations, can be omitted for reading |

#### Returns

`Promise`\<`T`\>

an aggregate

#### Defined in

[packages/es-cqrs/src/repository.ts:43](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/es-cqrs/src/repository.ts#L43)

___

### persist

▸ **persist**(`aggregate`): `Promise`\<`void`\>

Persist an aggregate by saving its events

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | `T` |

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/es-cqrs/src/repository.ts:54](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/es-cqrs/src/repository.ts#L54)
