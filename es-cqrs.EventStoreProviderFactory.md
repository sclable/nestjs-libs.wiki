# Interface: EventStoreProviderFactory

[es-cqrs](../wiki/es-cqrs).EventStoreProviderFactory

EventStore provider factory

Implement this factory to provide a custom event-store

## Table of contents

### Methods

- [createEventStore](../wiki/es-cqrs.EventStoreProviderFactory#createeventstore)

## Methods

### createEventStore

▸ **createEventStore**(`options`, `logger`, `eventRegistry`): `Promise`\<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\>

Create event-store

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) | event-store options |
| `logger` | `Logger` | nestjs logger |
| `eventRegistry` | `EventRegistry` | register for event constructors |

#### Returns

`Promise`\<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:55](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/interfaces/event-store-provider.ts#L55)
