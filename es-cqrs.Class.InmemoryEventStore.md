[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / InmemoryEventStore

# Class: InmemoryEventStore

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:44](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L44)

Default inmemory event-store implementation

Simplified version of inmemory wolkenkit-eventstore to demonstrate implementing a custom event-store

## Implements

- [`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)

## Constructors

### Constructor

> **new InmemoryEventStore**(`options`): `InmemoryEventStore`

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:46](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L46)

#### Parameters

##### options

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

#### Returns

`InmemoryEventStore`

## Methods

### close()

> **close**(): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:93](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L93)

Close event-store

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`close`](../wiki/es-cqrs.Interface.EventStoreProvider#close)

***

### getEvents()

> **getEvents**(`aggregateId`, `fromRevision`): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:52](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L52)

Get events for an aggregate

#### Parameters

##### aggregateId

`string`

##### fromRevision

`number`

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getEvents`](../wiki/es-cqrs.Interface.EventStoreProvider#getevents)

***

### getReplay()

> **getReplay**(`options?`): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:76](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L76)

Get events to replay (default is all)

#### Parameters

##### options?

[`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getReplay`](../wiki/es-cqrs.Interface.EventStoreProvider#getreplay)

***

### getReplayCount()

> **getReplayCount**(`options?`): `Promise`\<`number`\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:83](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L83)

Get count of events to replay (default is all)

#### Parameters

##### options?

[`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<`number`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getReplayCount`](../wiki/es-cqrs.Interface.EventStoreProvider#getreplaycount)

***

### getSnapshot()

> **getSnapshot**(`aggregateId`): `Promise`\<`EventSourcedAggregate` \| `undefined`\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:61](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L61)

Get the latest snapshot of an aggregate

#### Parameters

##### aggregateId

`string`

#### Returns

`Promise`\<`EventSourcedAggregate` \| `undefined`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getSnapshot`](../wiki/es-cqrs.Interface.EventStoreProvider#getsnapshot)

***

### init()

> **init**(): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:90](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L90)

Init event-store

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`init`](../wiki/es-cqrs.Interface.EventStoreProvider#init)

***

### saveEvents()

> **saveEvents**(`aggregate`): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:57](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L57)

Save events for an aggregate

Events are accessed through `Aggregate.getUncommittedEvents()`

#### Parameters

##### aggregate

[`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`saveEvents`](../wiki/es-cqrs.Interface.EventStoreProvider#saveevents)

***

### saveSnapshot()

> **saveSnapshot**(`aggregate`): `Promise`\<`void`\>

Defined in: [packages/es-cqrs/src/event-store/inmemory-event-store.ts:67](https://github.com/sclable/nestjs-libs/blob/61d269666a1768577b652c3e38d0d33f678ffd90/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L67)

Save a snapshot of an aggregate

#### Parameters

##### aggregate

`EventSourcedAggregate`

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`saveSnapshot`](../wiki/es-cqrs.Interface.EventStoreProvider#savesnapshot)
