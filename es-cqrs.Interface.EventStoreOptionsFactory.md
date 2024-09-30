[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreOptionsFactory

# Interface: EventStoreOptionsFactory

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

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:36](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/event-store/event-store-options.ts#L36)
