# Interface: EventStoreProvider

[es-cqrs](../wiki/es-cqrs).EventStoreProvider

## Implemented by

- [`InmemoryEventStore`](../wiki/es-cqrs.InmemoryEventStore)

## Table of contents

### Methods

- [close](../wiki/es-cqrs.EventStoreProvider#close)
- [getEvents](../wiki/es-cqrs.EventStoreProvider#getevents)
- [getReplay](../wiki/es-cqrs.EventStoreProvider#getreplay)
- [getReplayCount](../wiki/es-cqrs.EventStoreProvider#getreplaycount)
- [getSnapshot](../wiki/es-cqrs.EventStoreProvider#getsnapshot)
- [init](../wiki/es-cqrs.EventStoreProvider#init)
- [saveEvents](../wiki/es-cqrs.EventStoreProvider#saveevents)
- [saveSnapshot](../wiki/es-cqrs.EventStoreProvider#savesnapshot)

## Methods

### close

▸ **close**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:39](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L39)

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

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:21](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L21)

___

### getReplay

▸ **getReplay**(`options?`): `Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<[`Event`](../wiki/es-cqrs.Event)[]\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:33](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L33)

___

### getReplayCount

▸ **getReplayCount**(`options?`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<`number`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:35](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L35)

___

### getSnapshot

▸ **getSnapshot**(`aggregateId`): `Promise`<`undefined` \| `EventSourcedAggregate`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |

#### Returns

`Promise`<`undefined` \| `EventSourcedAggregate`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:29](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L29)

___

### init

▸ **init**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:37](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L37)

___

### saveEvents

▸ **saveEvents**(`aggregate`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | [`Aggregate`](../wiki/es-cqrs.Aggregate) |

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:27](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L27)

___

### saveSnapshot

▸ **saveSnapshot**(`aggregate`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | `EventSourcedAggregate` |

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:31](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event-store-provider.ts#L31)
