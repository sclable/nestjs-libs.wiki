[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / InmemoryEventStore

# Class: InmemoryEventStore

Default inmemory event-store implementation

Simplified version of inmemory wolkenkit-eventstore to demonstrate implementing a custom event-store

## Implements

- [`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)

## Constructors

### new InmemoryEventStore()

> **new InmemoryEventStore**(`options`): [`InmemoryEventStore`](../wiki/es-cqrs.Class.InmemoryEventStore)

#### Parameters

• **options**: [`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

#### Returns

[`InmemoryEventStore`](../wiki/es-cqrs.Class.InmemoryEventStore)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:46](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L46)

## Methods

### close()

> **close**(): `Promise`\<`void`\>

Close event-store

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`close`](../wiki/es-cqrs.Interface.EventStoreProvider#close)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:93](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L93)

***

### getEvents()

> **getEvents**(`aggregateId`, `fromRevision`): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Get events for an aggregate

#### Parameters

• **aggregateId**: `string`

• **fromRevision**: `number`

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getEvents`](../wiki/es-cqrs.Interface.EventStoreProvider#getevents)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:52](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L52)

***

### getReplay()

> **getReplay**(`options`?): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Get events to replay (default is all)

#### Parameters

• **options?**: [`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getReplay`](../wiki/es-cqrs.Interface.EventStoreProvider#getreplay)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:76](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L76)

***

### getReplayCount()

> **getReplayCount**(`options`?): `Promise`\<`number`\>

Get count of events to replay (default is all)

#### Parameters

• **options?**: [`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<`number`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getReplayCount`](../wiki/es-cqrs.Interface.EventStoreProvider#getreplaycount)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:83](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L83)

***

### getSnapshot()

> **getSnapshot**(`aggregateId`): `Promise`\<`undefined` \| `EventSourcedAggregate`\>

Get the latest snapshot of an aggregate

#### Parameters

• **aggregateId**: `string`

#### Returns

`Promise`\<`undefined` \| `EventSourcedAggregate`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`getSnapshot`](../wiki/es-cqrs.Interface.EventStoreProvider#getsnapshot)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:61](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L61)

***

### init()

> **init**(): `Promise`\<`void`\>

Init event-store

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`init`](../wiki/es-cqrs.Interface.EventStoreProvider#init)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:90](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L90)

***

### saveEvents()

> **saveEvents**(`aggregate`): `Promise`\<`void`\>

Save events for an aggregate

Events are accessed through `Aggregate.getUncommittedEvents()`

#### Parameters

• **aggregate**: [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`saveEvents`](../wiki/es-cqrs.Interface.EventStoreProvider#saveevents)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:57](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L57)

***

### saveSnapshot()

> **saveSnapshot**(`aggregate`): `Promise`\<`void`\>

Save a snapshot of an aggregate

#### Parameters

• **aggregate**: `EventSourcedAggregate`

#### Returns

`Promise`\<`void`\>

#### Implementation of

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider).[`saveSnapshot`](../wiki/es-cqrs.Interface.EventStoreProvider#savesnapshot)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:67](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L67)
