[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreProvider

# Interface: EventStoreProvider

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:19](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L19)

EventStore provider interface

The user is responsible for implementing this interface to provide an event-store. If it is ommited, the default
`wolkenkit-eventstore` will be used

## Methods

### close()

> **close**(): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:39](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L39)

Close event-store

#### Returns

`Promise`\<`void`\>

***

### getEvents()

> **getEvents**(`aggregateId`, `fromRevision`): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:21](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L21)

Get events for an aggregate

#### Parameters

##### aggregateId

`string`

##### fromRevision

`number`

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

***

### getReplay()

> **getReplay**(`options?`): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:33](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L33)

Get events to replay (default is all)

#### Parameters

##### options?

[`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

***

### getReplayCount()

> **getReplayCount**(`options?`): `Promise`\<`number`\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:35](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L35)

Get count of events to replay (default is all)

#### Parameters

##### options?

[`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<`number`\>

***

### getSnapshot()

> **getSnapshot**(`aggregateId`): `Promise`\<`EventSourcedAggregate` \| `undefined`\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:29](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L29)

Get the latest snapshot of an aggregate

#### Parameters

##### aggregateId

`string`

#### Returns

`Promise`\<`EventSourcedAggregate` \| `undefined`\>

***

### init()

> **init**(): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:37](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L37)

Init event-store

#### Returns

`Promise`\<`void`\>

***

### saveEvents()

> **saveEvents**(`aggregate`): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:27](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L27)

Save events for an aggregate

Events are accessed through `Aggregate.getUncommittedEvents()`

#### Parameters

##### aggregate

[`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

#### Returns

`Promise`\<`void`\>

***

### saveSnapshot()

> **saveSnapshot**(`aggregate`): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:31](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event-store-provider.ts#L31)

Save a snapshot of an aggregate

#### Parameters

##### aggregate

`EventSourcedAggregate`

#### Returns

`Promise`\<`void`\>
