# Class: StorageManager

[storage](../wiki/storage).StorageManager

Storage Manager Service

Inject it for

## Table of contents

### Constructors

- [constructor](../wiki/storage.StorageManager#constructor-1)

### Properties

- [disks](../wiki/storage.StorageManager#disks-1)

### Methods

- [disk](../wiki/storage.StorageManager#disk-1)
- [initDisk](../wiki/storage.StorageManager#initdisk-1)
- [assertNever](../wiki/storage.StorageManager#assertnever-1)

## Constructors

### constructor

• **new StorageManager**(`storageModuleOptions`, `queueService`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `storageModuleOptions` | [`StorageModuleOptions`](../wiki/storage.StorageModuleOptions) |
| `queueService` | `QueueServiceContract` |

#### Defined in

[packages/storage/src/storage.manager.ts:29](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/storage/src/storage.manager.ts#L29)

## Properties

### disks

• `Private` `Readonly` **disks**: `Map`<[`StorageType`](../wiki/storage.StorageType), [`StorageDriverContract`](../wiki/storage.StorageDriverContract)\>

#### Defined in

[packages/storage/src/storage.manager.ts:24](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/storage/src/storage.manager.ts#L24)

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

[packages/storage/src/storage.manager.ts:39](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/storage/src/storage.manager.ts#L39)

___

### initDisk

▸ `Private` **initDisk**(`driver`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `driver` | [`StorageType`](../wiki/storage.StorageType) |

#### Returns

`void`

#### Defined in

[packages/storage/src/storage.manager.ts:54](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/storage/src/storage.manager.ts#L54)

___

### assertNever

▸ `Static` `Private` **assertNever**(`object`): `never`

#### Parameters

| Name | Type |
| :------ | :------ |
| `object` | `never` |

#### Returns

`never`

#### Defined in

[packages/storage/src/storage.manager.ts:35](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/storage/src/storage.manager.ts#L35)
