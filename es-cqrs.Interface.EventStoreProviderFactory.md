[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreProviderFactory

# Interface: EventStoreProviderFactory

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:47](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/es-cqrs/src/interfaces/event-store-provider.ts#L47)

EventStore provider factory

Implement this factory to provide a custom event-store

## Methods

### createEventStore()

> **createEventStore**(`options`, `logger`, `eventRegistry`): `Promise`\<[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)\>

Defined in: [packages/es-cqrs/src/interfaces/event-store-provider.ts:55](https://github.com/sclable/nestjs-libs/blob/71decf30fe53034f6dc792c64f319d2cca454a2c/packages/es-cqrs/src/interfaces/event-store-provider.ts#L55)

Create event-store

#### Parameters

##### options

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

event-store options

##### logger

`Logger`

nestjs logger

##### eventRegistry

`EventRegistry`

register for event constructors

#### Returns

`Promise`\<[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)\>
