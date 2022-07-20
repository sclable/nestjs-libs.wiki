# Class: StorageModule

[storage](../wiki/storage).StorageModule

## Table of contents

### Constructors

- [constructor](../wiki/storage.StorageModule#constructor)

### Methods

- [createQueueServiceProvider](../wiki/storage.StorageModule#createqueueserviceprovider)
- [forRoot](../wiki/storage.StorageModule#forroot)
- [forRootAsync](../wiki/storage.StorageModule#forrootasync)

## Constructors

### constructor

• **new StorageModule**()

## Methods

### createQueueServiceProvider

▸ `Static` `Private` **createQueueServiceProvider**(): `Provider`<`undefined` \| `QueueServiceContract`\>

#### Returns

`Provider`<`undefined` \| `QueueServiceContract`\>

#### Defined in

[packages/storage/src/storage.module.ts:66](https://github.com/sclable/nestjs-libs/blob/6672929/packages/storage/src/storage.module.ts#L66)

___

### forRoot

▸ `Static` **forRoot**(`options`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`StorageModuleOptions`](../wiki/storage.StorageModuleOptions) |

#### Returns

`DynamicModule`

#### Defined in

[packages/storage/src/storage.module.ts:42](https://github.com/sclable/nestjs-libs/blob/6672929/packages/storage/src/storage.module.ts#L42)

___

### forRootAsync

▸ `Static` **forRootAsync**(`asyncOptions`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `asyncOptions` | `AsyncProvider`<[`StorageModuleOptions`](../wiki/storage.StorageModuleOptions)\> |

#### Returns

`DynamicModule`

#### Defined in

[packages/storage/src/storage.module.ts:54](https://github.com/sclable/nestjs-libs/blob/6672929/packages/storage/src/storage.module.ts#L54)
