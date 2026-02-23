[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreOptionsFactory

# Interface: EventStoreOptionsFactory

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:35](https://github.com/sclable/nestjs-libs/blob/69af250ed7669ade619e4b1903a70f035e508c7b/packages/es-cqrs/src/event-store/event-store-options.ts#L35)

Implement this factory interface to create a options for the event store

Example:
```typescript
class OptionsFactory implements EventStoreOptionsFactory {
  public async createEventStoreOptions() {
    return { logging: true }
  }
}
```

## Methods

### createEventStoreOptions()

> **createEventStoreOptions**(): [`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:36](https://github.com/sclable/nestjs-libs/blob/69af250ed7669ade619e4b1903a70f035e508c7b/packages/es-cqrs/src/event-store/event-store-options.ts#L36)

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>
