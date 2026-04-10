[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageModuleOptions

# Interface: StorageModuleOptions

Defined in: [packages/storage/src/interfaces/storage-module-options.interface.ts:11](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/storage/src/interfaces/storage-module-options.interface.ts#L11)

## Properties

### config

> **config**: `object`

Defined in: [packages/storage/src/interfaces/storage-module-options.interface.ts:20](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/storage/src/interfaces/storage-module-options.interface.ts#L20)

Driver configurations

#### azure-blob-storage?

> `optional` **azure-blob-storage**: `AzureBlobStorageAdapterOptions`

#### dummy?

> `optional` **dummy**: `DummyStorageAdapterOptions`

#### local?

> `optional` **local**: `LocalStorageAdapterOptions`

#### minio?

> `optional` **minio**: `MinioStorageAdapterOptions`

***

### defaultDriver

> **defaultDriver**: [`StorageType`](../wiki/storage.Enumeration.StorageType)

Defined in: [packages/storage/src/interfaces/storage-module-options.interface.ts:16](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/storage/src/interfaces/storage-module-options.interface.ts#L16)

Default storage driver
Used for access without specifying storage driver

***

### queueService?

> `optional` **queueService**: `QueueServiceContract`

Defined in: [packages/storage/src/interfaces/storage-module-options.interface.ts:18](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/storage/src/interfaces/storage-module-options.interface.ts#L18)

Optional queue service provider for storage events
