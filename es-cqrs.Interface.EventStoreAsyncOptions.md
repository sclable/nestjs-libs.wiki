[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreAsyncOptions

# Interface: EventStoreAsyncOptions

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:93](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/es-cqrs/src/event-store/event-store-options.ts#L93)

Asyncronous options for the event store

Example (`useFactory`): `app.module.ts`
```typescript
@Module({
  imports: [
    ESCQRSModule.forRootAsync({
      inject: [GlobalOptionsProvider]
      useFactory: async (globalOptions: GlobalOptionsProvider) => {
        return await globalOptions.getEventStoreOptions()
      }
    }),
    MyModule,
  ]
})
```

Example (`useClass` / `useExisting`): `app.module.ts`
```typescript
class OptionsFactory implements EventStoreOptionsFactory {
  public async createEventStoreOptions() {
    return { logging: true }
  }
}

@Module({
  imports: [
    ESCQRSModule.forRootAsync({
      useClass: OptionsFactory
    }),
    MyModule,
  ]
})
```

It is also possible to add additional imports for the options factory if the service required is in another module

Example (`imports`): `app.module.ts`
```typescript
@Module({
  imports: [
    ESCQRSModule.forRootAsync({
      imports: [GlobalOptionsModule]
      inject: [GlobalOptionsProvider]
      useFactory: async (globalOptions: GlobalOptionsProvider) => {
        return await globalOptions.getEventStoreOptions()
      }
    }),
    MyModule,
  ]
})
```

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Properties

### inject?

> `optional` **inject**: `any`[]

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:95](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/es-cqrs/src/event-store/event-store-options.ts#L95)

***

### useClass?

> `optional` **useClass**: `Type`\<[`EventStoreOptionsFactory`](../wiki/es-cqrs.Interface.EventStoreOptionsFactory)\>

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:96](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/es-cqrs/src/event-store/event-store-options.ts#L96)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`EventStoreOptionsFactory`](../wiki/es-cqrs.Interface.EventStoreOptionsFactory)\>

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:97](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/es-cqrs/src/event-store/event-store-options.ts#L97)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => [`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:99](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/es-cqrs/src/event-store/event-store-options.ts#L99)

#### Parameters

##### args

...`any`[]

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions) \| `Promise`\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>
