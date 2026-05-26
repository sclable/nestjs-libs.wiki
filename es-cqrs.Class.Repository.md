[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / Repository

# Class: Repository\<T\>

Defined in: [packages/es-cqrs/src/repository.ts:24](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/es-cqrs/src/repository.ts#L24)

An aggregate repository is a storage handler for aggregates. It recreates an aggregate every time from the event
store, but to speed things up, it first tries to load up a snapshot of the aggregate. It is also responsible for
persisting the aggregate by saving its events.

## Type Parameters

### T

`T` *extends* [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

an [[Aggregate]]

## Methods

### find()

> **find**(`id`, `userId?`): `Promise`\<`T`\>

Defined in: [packages/es-cqrs/src/repository.ts:43](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/es-cqrs/src/repository.ts#L43)

Recreate an aggregate from the events

#### Parameters

##### id

`string`

aggregate id

##### userId?

`string`

user id for subsequent operations, can be omitted for reading

#### Returns

`Promise`\<`T`\>

an aggregate

***

### persist()

> **persist**(`aggregate`): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/repository.ts:54](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/es-cqrs/src/repository.ts#L54)

Persist an aggregate by saving its events

#### Parameters

##### aggregate

`T`

#### Returns

`Promise`\<`void`\>
