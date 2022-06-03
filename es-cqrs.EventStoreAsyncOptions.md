# Interface: EventStoreAsyncOptions

[es-cqrs](../wiki/es-cqrs).EventStoreAsyncOptions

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

## Hierarchy

- `Pick`<`ModuleMetadata`, ``"imports"``\>

  ↳ **`EventStoreAsyncOptions`**

## Table of contents

### Properties

- [inject](../wiki/es-cqrs.EventStoreAsyncOptions#inject-1)
- [useClass](../wiki/es-cqrs.EventStoreAsyncOptions#useclass-1)
- [useExisting](../wiki/es-cqrs.EventStoreAsyncOptions#useexisting-1)

### Methods

- [useFactory](../wiki/es-cqrs.EventStoreAsyncOptions#usefactory-1)

## Properties

### inject

• `Optional` **inject**: `any`[]

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:95](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/event-store-options.ts#L95)

___

### useClass

• `Optional` **useClass**: `Type`<[`EventStoreOptionsFactory`](../wiki/es-cqrs.EventStoreOptionsFactory)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:96](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/event-store-options.ts#L96)

___

### useExisting

• `Optional` **useExisting**: `Type`<[`EventStoreOptionsFactory`](../wiki/es-cqrs.EventStoreOptionsFactory)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:97](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/event-store-options.ts#L97)

## Methods

### useFactory

▸ `Optional` **useFactory**(...`args`): [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:99](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/event-store-options.ts#L99)
