# Class: InmemoryEventStore

[es-cqrs](../wiki/es-cqrs).InmemoryEventStore

Default inmemory event-store implementation

Simplified version of inmemory wolkenkit-eventstore to demonstrate implementing a custom event-store

## Implements

- [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.InmemoryEventStore#constructor-1)

### Properties

- [db](../wiki/es-cqrs.InmemoryEventStore#db-1)

### Methods

- [close](../wiki/es-cqrs.InmemoryEventStore#close-1)
- [getEvents](../wiki/es-cqrs.InmemoryEventStore#getevents-1)
- [getReplay](../wiki/es-cqrs.InmemoryEventStore#getreplay-1)
- [getReplayCount](../wiki/es-cqrs.InmemoryEventStore#getreplaycount-1)
- [getSnapshot](../wiki/es-cqrs.InmemoryEventStore#getsnapshot-1)
- [init](../wiki/es-cqrs.InmemoryEventStore#init-1)
- [saveEvents](../wiki/es-cqrs.InmemoryEventStore#saveevents-1)
- [saveSnapshot](../wiki/es-cqrs.InmemoryEventStore#savesnapshot-1)

## Constructors

### constructor

• **new InmemoryEventStore**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) |

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:46](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L46)

## Properties

### db

• `Private` **db**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `events` | [`Event`](../wiki/es-cqrs.Event)[] |
| `snapshots` | `EventSourcedAggregate`[] |

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:45](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L45)

## Methods

### close

▸ **close**(): `Promise`<`void`\>

Close event-store

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[close](../wiki/es-cqrs.EventStoreProvider#close-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:93](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L93)

___

### getEvents

▸ **getEvents**(`aggregateId`, `fromRevision`): `Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

Get events for an aggregate

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `fromRevision` | `number` |

#### Returns

`Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getEvents](../wiki/es-cqrs.EventStoreProvider#getevents-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:52](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L52)

___

### getReplay

▸ **getReplay**(`options?`): `Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

Get events to replay (default is all)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getReplay](../wiki/es-cqrs.EventStoreProvider#getreplay-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:76](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L76)

___

### getReplayCount

▸ **getReplayCount**(`options?`): `Promise`<`number`\>

Get count of events to replay (default is all)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<`number`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getReplayCount](../wiki/es-cqrs.EventStoreProvider#getreplaycount-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:83](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L83)

___

### getSnapshot

▸ **getSnapshot**(`aggregateId`): `Promise`<`undefined` \| `EventSourcedAggregate`\>

Get the latest snapshot of an aggregate

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |

#### Returns

`Promise`<`undefined` \| `EventSourcedAggregate`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getSnapshot](../wiki/es-cqrs.EventStoreProvider#getsnapshot-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:61](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L61)

___

### init

▸ **init**(): `Promise`<`void`\>

Init event-store

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[init](../wiki/es-cqrs.EventStoreProvider#init-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:90](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L90)

___

### saveEvents

▸ **saveEvents**(`aggregate`): `Promise`<`void`\>

Save events for an aggregate

Events are accessed through `Aggregate.getUncommittedEvents()`

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | [`Aggregate`](../wiki/es-cqrs.Aggregate) |

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[saveEvents](../wiki/es-cqrs.EventStoreProvider#saveevents-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:57](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L57)

___

### saveSnapshot

▸ **saveSnapshot**(`aggregate`): `Promise`<`void`\>

Save a snapshot of an aggregate

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | `EventSourcedAggregate` |

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[saveSnapshot](../wiki/es-cqrs.EventStoreProvider#savesnapshot-1)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:67](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L67)
