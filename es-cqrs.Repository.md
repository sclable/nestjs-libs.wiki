# Class: Repository<T\>

[es-cqrs](../wiki/es-cqrs).Repository

An aggregate repository is a storage handler for aggregates. It recreates an aggregate every time from the event
store, but to speed things up, it first tries to load up a snapshot of the aggregate. It is also responsible for
persisting the aggregate by saving its events.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate) | an [Aggregate](../wiki/es-cqrs.Aggregate) |

## Table of contents

### Methods

- [find](../wiki/es-cqrs.Repository#find-1)
- [persist](../wiki/es-cqrs.Repository#persist-1)

## Methods

### find

▸ **find**(`id`, `userId?`): `Promise`<`T`\>

Recreate an aggregate from the events

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `id` | `string` | aggregate id |
| `userId?` | `string` | user id for subsequent operations, can be omitted for reading |

#### Returns

`Promise`<`T`\>

an aggregate

#### Defined in

[packages/es-cqrs/src/repository.ts:43](https://github.com/sclable/nestjs-libs/blob/1e555b5/packages/es-cqrs/src/repository.ts#L43)

___

### persist

▸ **persist**(`aggregate`): `Promise`<`void`\>

Persist an aggregate by saving its events

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | `T` |

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/es-cqrs/src/repository.ts:54](https://github.com/sclable/nestjs-libs/blob/1e555b5/packages/es-cqrs/src/repository.ts#L54)
