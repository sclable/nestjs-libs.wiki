# Class: StorageManager

[storage](../wiki/storage).StorageManager

Storage Manager Service

Inject it for

## Table of contents

### Constructors

- [constructor](../wiki/storage.StorageManager#constructor)

### Properties

- [disks](../wiki/storage.StorageManager#disks)
- [queueService](../wiki/storage.StorageManager#queueservice)
- [storageModuleOptions](../wiki/storage.StorageManager#storagemoduleoptions)

### Methods

- [disk](../wiki/storage.StorageManager#disk)
- [initDisk](../wiki/storage.StorageManager#initdisk)
- [assertNever](../wiki/storage.StorageManager#assertnever)

## Constructors

### constructor

• **new StorageManager**(`storageModuleOptions`, `queueService`): [`StorageManager`](../wiki/storage.StorageManager)

#### Parameters

| Name | Type |
| :------ | :------ |
| `storageModuleOptions` | [`StorageModuleOptions`](../wiki/storage.StorageModuleOptions) |
| `queueService` | `QueueServiceContract` |

#### Returns

[`StorageManager`](../wiki/storage.StorageManager)

#### Defined in

[packages/storage/src/storage.manager.ts:29](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L29)

## Properties

### disks

• `Private` `Readonly` **disks**: `Map`\<[`StorageType`](../wiki/storage.StorageType), [`StorageDriverContract`](../wiki/storage.StorageDriverContract)\>

#### Defined in

[packages/storage/src/storage.manager.ts:24](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L24)

___

### queueService

• `Private` `Readonly` **queueService**: `QueueServiceContract`

#### Defined in

[packages/storage/src/storage.manager.ts:32](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L32)

___

### storageModuleOptions

• `Private` `Readonly` **storageModuleOptions**: [`StorageModuleOptions`](../wiki/storage.StorageModuleOptions)

#### Defined in

[packages/storage/src/storage.manager.ts:31](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L31)

## Methods

### disk

▸ **disk**(`driver?`): [`StorageDriverContract`](../wiki/storage.StorageDriverContract)

#### Parameters

| Name | Type |
| :------ | :------ |
| `driver?` | [`StorageType`](../wiki/storage.StorageType) |

#### Returns

[`StorageDriverContract`](../wiki/storage.StorageDriverContract)

#### Defined in

[packages/storage/src/storage.manager.ts:39](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L39)

___

### initDisk

▸ **initDisk**(`driver`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `driver` | [`StorageType`](../wiki/storage.StorageType) |

#### Returns

`void`

#### Defined in

[packages/storage/src/storage.manager.ts:54](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L54)

___

### assertNever

▸ **assertNever**(`object`): `never`

#### Parameters

| Name | Type |
| :------ | :------ |
| `object` | `never` |

#### Returns

`never`

#### Defined in

[packages/storage/src/storage.manager.ts:35](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.manager.ts#L35)
