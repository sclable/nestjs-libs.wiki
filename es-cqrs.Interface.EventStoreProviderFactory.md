[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreProviderFactory

# Interface: EventStoreProviderFactory

EventStore provider factory

Implement this factory to provide a custom event-store

## Methods

### createEventStore()

> **createEventStore**(`options`, `logger`, `eventRegistry`): `Promise`\<[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)\>

Create event-store

#### Parameters

• **options**: [`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

event-store options

• **logger**: `Logger`

nestjs logger

• **eventRegistry**: `EventRegistry`

register for event constructors

#### Returns

`Promise`\<[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)\>

#### Defined in

[packages/es-cqrs/src/interfaces/event-store-provider.ts:55](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/interfaces/event-store-provider.ts#L55)
