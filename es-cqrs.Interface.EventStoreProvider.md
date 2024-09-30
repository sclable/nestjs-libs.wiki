[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreProvider

# Interface: EventStoreProvider

EventStore provider interface

The user is responsible for implementing this interface to provide an event-store. If it is ommited, the default
`wolkenkit-eventstore` will be used

## Methods

### close()

> **close**(): `Promise`\<`void`\>

Close event-store

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:39](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L39)

***

### getEvents()

> **getEvents**(`aggregateId`, `fromRevision`): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Get events for an aggregate

#### Parameters

• **aggregateId**: `string`

• **fromRevision**: `number`

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:21](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L21)

***

### getReplay()

> **getReplay**(`options`?): `Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

Get events to replay (default is all)

#### Parameters

• **options?**: [`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<[`Event`](../wiki/es-cqrs.Interface.Event)[]\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:33](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L33)

***

### getReplayCount()

> **getReplayCount**(`options`?): `Promise`\<`number`\>

Get count of events to replay (default is all)

#### Parameters

• **options?**: [`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

#### Returns

`Promise`\<`number`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:35](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L35)

***

### getSnapshot()

> **getSnapshot**(`aggregateId`): `Promise`\<`undefined` \| `EventSourcedAggregate`\>

Get the latest snapshot of an aggregate

#### Parameters

• **aggregateId**: `string`

#### Returns

`Promise`\<`undefined` \| `EventSourcedAggregate`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:29](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L29)

***

### init()

> **init**(): `Promise`\<`void`\>

Init event-store

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:37](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L37)

***

### saveEvents()

> **saveEvents**(`aggregate`): `Promise`\<`void`\>

Save events for an aggregate

Events are accessed through `Aggregate.getUncommittedEvents()`

#### Parameters

• **aggregate**: [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:27](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L27)

***

### saveSnapshot()

> **saveSnapshot**(`aggregate`): `Promise`\<`void`\>

Save a snapshot of an aggregate

#### Parameters

• **aggregate**: `EventSourcedAggregate`

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:31](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/interfaces/event-store-provider.ts#L31)
