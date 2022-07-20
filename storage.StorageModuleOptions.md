# Interface: StorageModuleOptions

[storage](../wiki/storage).StorageModuleOptions

## Table of contents

### Properties

- [config](../wiki/storage.StorageModuleOptions#config)
- [defaultDriver](../wiki/storage.StorageModuleOptions#defaultdriver)
- [queueService](../wiki/storage.StorageModuleOptions#queueservice)

## Properties

### config

• **config**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `azure-blob-storage?` | `AzureBlobStorageAdapterOptions` |
| `dummy?` | `DummyStorageAdapterOptions` |
| `local?` | `LocalStorageAdapterOptions` |
| `minio?` | `MinioStorageAdapterOptions` |

#### Defined in

[packages/storage/src/interfaces/storage-module-options.interface.ts:20](https://github.com/sclable/nestjs-libs/blob/6672929/packages/storage/src/interfaces/storage-module-options.interface.ts#L20)

___

### defaultDriver

• **defaultDriver**: [`StorageType`](../wiki/storage.StorageType)

#### Defined in

[packages/storage/src/interfaces/storage-module-options.interface.ts:16](https://github.com/sclable/nestjs-libs/blob/6672929/packages/storage/src/interfaces/storage-module-options.interface.ts#L16)

___

### queueService

• `Optional` **queueService**: `QueueServiceContract`

#### Defined in

[packages/storage/src/interfaces/storage-module-options.interface.ts:18](https://github.com/sclable/nestjs-libs/blob/6672929/packages/storage/src/interfaces/storage-module-options.interface.ts#L18)
