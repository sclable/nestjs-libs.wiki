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

[packages/es-cqrs/src/interfaces/event-store-provider.ts:55](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/es-cqrs/src/interfaces/event-store-provider.ts#L55)
