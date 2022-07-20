# Interface: EventStoreAsyncOptions

[es-cqrs](../wiki/es-cqrs).EventStoreAsyncOptions

## Hierarchy

- `Pick`<`ModuleMetadata`, ``"imports"``\>

  ↳ **`EventStoreAsyncOptions`**

## Table of contents

### Properties

- [inject](../wiki/es-cqrs.EventStoreAsyncOptions#inject)
- [useClass](../wiki/es-cqrs.EventStoreAsyncOptions#useclass)
- [useExisting](../wiki/es-cqrs.EventStoreAsyncOptions#useexisting)
- [useFactory](../wiki/es-cqrs.EventStoreAsyncOptions#usefactory)

## Properties

### inject

• `Optional` **inject**: `any`[]

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:95](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/event-store/event-store-options.ts#L95)

___

### useClass

• `Optional` **useClass**: `Type`<[`EventStoreOptionsFactory`](../wiki/es-cqrs.EventStoreOptionsFactory)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:96](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/event-store/event-store-options.ts#L96)

___

### useExisting

• `Optional` **useExisting**: `Type`<[`EventStoreOptionsFactory`](../wiki/es-cqrs.EventStoreOptionsFactory)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:97](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/event-store/event-store-options.ts#L97)

___

### useFactory

• `Optional` **useFactory**: (...`args`: `any`[]) => [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

#### Type declaration

▸ (...`args`): [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) \| `Promise`<[`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)\>

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:99](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/event-store/event-store-options.ts#L99)
