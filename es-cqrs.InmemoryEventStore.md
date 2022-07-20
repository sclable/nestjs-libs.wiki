# Class: InmemoryEventStore

[es-cqrs](../wiki/es-cqrs).InmemoryEventStore

## Implements

- [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.InmemoryEventStore#constructor)

### Properties

- [db](../wiki/es-cqrs.InmemoryEventStore#db)

### Methods

- [close](../wiki/es-cqrs.InmemoryEventStore#close)
- [getEvents](../wiki/es-cqrs.InmemoryEventStore#getevents)
- [getReplay](../wiki/es-cqrs.InmemoryEventStore#getreplay)
- [getReplayCount](../wiki/es-cqrs.InmemoryEventStore#getreplaycount)
- [getSnapshot](../wiki/es-cqrs.InmemoryEventStore#getsnapshot)
- [init](../wiki/es-cqrs.InmemoryEventStore#init)
- [saveEvents](../wiki/es-cqrs.InmemoryEventStore#saveevents)
- [saveSnapshot](../wiki/es-cqrs.InmemoryEventStore#savesnapshot)

## Constructors

### constructor

• **new InmemoryEventStore**(`options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) |

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:46](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L46)

## Properties

### db

• `Private` **db**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `events` | [`Event`](../wiki/es-cqrs.Event)[] |
| `snapshots` | `EventSourcedAggregate`[] |

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:45](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L45)

## Methods

### close

▸ **close**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[close](../wiki/es-cqrs.EventStoreProvider#close)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:93](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L93)

___

### getEvents

▸ **getEvents**(`aggregateId`, `fromRevision`): `Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `fromRevision` | `number` |

#### Returns

`Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getEvents](../wiki/es-cqrs.EventStoreProvider#getevents)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:52](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L52)

___

### getReplay

▸ **getReplay**(`options?`): `Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getReplay](../wiki/es-cqrs.EventStoreProvider#getreplay)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:76](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L76)

___

### getReplayCount

▸ **getReplayCount**(`options?`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<`number`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getReplayCount](../wiki/es-cqrs.EventStoreProvider#getreplaycount)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:83](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L83)

___

### getSnapshot

▸ **getSnapshot**(`aggregateId`): `Promise`<`undefined` \| `EventSourcedAggregate`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |

#### Returns

`Promise`<`undefined` \| `EventSourcedAggregate`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[getSnapshot](../wiki/es-cqrs.EventStoreProvider#getsnapshot)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:61](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L61)

___

### init

▸ **init**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[init](../wiki/es-cqrs.EventStoreProvider#init)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:90](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L90)

___

### saveEvents

▸ **saveEvents**(`aggregate`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | [`Aggregate`](../wiki/es-cqrs.Aggregate) |

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[saveEvents](../wiki/es-cqrs.EventStoreProvider#saveevents)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:57](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L57)

___

### saveSnapshot

▸ **saveSnapshot**(`aggregate`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | `EventSourcedAggregate` |

#### Returns

`Promise`<`void`\>

#### Implementation of

[EventStoreProvider](../wiki/es-cqrs.EventStoreProvider).[saveSnapshot](../wiki/es-cqrs.EventStoreProvider#savesnapshot)

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:67](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L67)
