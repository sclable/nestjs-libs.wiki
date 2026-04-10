[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreOptionsFactory

# Interface: EventStoreOptionsFactory

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:35](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/es-cqrs/src/event-store/event-store-options.ts#L35)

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

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:36](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/es-cqrs/src/event-store/event-store-options.ts#L36)

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>
