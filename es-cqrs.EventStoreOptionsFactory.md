# Interface: EventStoreOptionsFactory

[es-cqrs](../wiki/es-cqrs).EventStoreOptionsFactory

Implement this factory interface to create a options for the event store

Example:
```typescript
class OptionsFactory implements EventStoreOptionsFactory {
  public async createEventStoreOptions() {
    return { logging: true }
  }
}
```

## Table of contents

### Methods

- [createEventStoreOptions](../wiki/es-cqrs.EventStoreOptionsFactory#createeventstoreoptions)

## Methods

### createEventStoreOptions

▸ **createEventStoreOptions**(): [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:36](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/event-store-options.ts#L36)
