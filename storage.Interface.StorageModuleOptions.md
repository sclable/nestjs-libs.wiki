[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageModuleOptions

# Interface: StorageModuleOptions

## Properties

### config

> **config**: `object`

Driver configurations

#### azure-blob-storage?

> `optional` **azure-blob-storage**: `AzureBlobStorageAdapterOptions`

#### dummy?

> `optional` **dummy**: `DummyStorageAdapterOptions`

#### local?

> `optional` **local**: `LocalStorageAdapterOptions`

#### minio?

> `optional` **minio**: `MinioStorageAdapterOptions`

#### Defined in

[packages/storage/src/interfaces/storage-module-options.interface.ts:20](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/storage/src/interfaces/storage-module-options.interface.ts#L20)

***

### defaultDriver

> **defaultDriver**: [`StorageType`](../wiki/storage.Enumeration.StorageType)

Default storage driver
Used for access without specifying storage driver

#### Defined in

[packages/storage/src/interfaces/storage-module-options.interface.ts:16](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/storage/src/interfaces/storage-module-options.interface.ts#L16)

***

### queueService?

> `optional` **queueService**: `QueueServiceContract`

Optional queue service provider for storage events

#### Defined in

[packages/storage/src/interfaces/storage-module-options.interface.ts:18](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/storage/src/interfaces/storage-module-options.interface.ts#L18)
