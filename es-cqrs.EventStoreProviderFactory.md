# Interface: EventStoreProviderFactory

[es-cqrs](../wiki/es-cqrs).EventStoreProviderFactory

## Table of contents

### Methods

- [createEventStore](../wiki/es-cqrs.EventStoreProviderFactory#createeventstore)

## Methods

### createEventStore

▸ **createEventStore**(`options`, `logger`, `eventRegistry`): `Promise`<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) |
| `logger` | `Logger` |
| `eventRegistry` | `EventRegistry` |

#### Returns

`Promise`<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:55](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/interfaces/event-store-provider.ts#L55)
