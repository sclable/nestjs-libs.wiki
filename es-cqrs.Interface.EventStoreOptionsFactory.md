[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreOptionsFactory

# Interface: EventStoreOptionsFactory

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:35](https://github.com/sclable/nestjs-libs/blob/438ac4b98dc06ef5c63325f753059b6a974e7d31/packages/es-cqrs/src/event-store/event-store-options.ts#L35)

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

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:36](https://github.com/sclable/nestjs-libs/blob/438ac4b98dc06ef5c63325f753059b6a974e7d31/packages/es-cqrs/src/event-store/event-store-options.ts#L36)

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>
