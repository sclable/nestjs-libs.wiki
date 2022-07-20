# Class: ReplayService

[es-cqrs](../wiki/es-cqrs).ReplayService

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.ReplayService#constructor)

### Methods

- [replay](../wiki/es-cqrs.ReplayService#replay)

## Constructors

### constructor

• **new ReplayService**(`eventStore`, `eventBus`, `logger`, `options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventStore` | [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider) |
| `eventBus` | [`EventBus`](../wiki/es-cqrs.EventBus) |
| `logger` | `Logger` |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) |

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:57](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/replay.service.ts#L57)

## Methods

### replay

▸ **replay**(`replayOptions?`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `replayOptions?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) |

#### Returns

`Promise`<`number`\>

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:68](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/event-store/replay.service.ts#L68)
