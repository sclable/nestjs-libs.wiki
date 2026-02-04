[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageManager

# Class: StorageManager

Defined in: [packages/storage/src/storage.manager.ts:23](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/storage/src/storage.manager.ts#L23)

Storage Manager Service

Inject it for

## Constructors

### Constructor

> **new StorageManager**(`storageModuleOptions`, `queueService`): `StorageManager`

Defined in: [packages/storage/src/storage.manager.ts:29](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/storage/src/storage.manager.ts#L29)

#### Parameters

##### storageModuleOptions

[`StorageModuleOptions`](../wiki/storage.Interface.StorageModuleOptions)

##### queueService

`QueueServiceContract`

#### Returns

`StorageManager`

## Methods

### disk()

> **disk**(`driver?`): [`StorageDriverContract`](../wiki/storage.Interface.StorageDriverContract)

Defined in: [packages/storage/src/storage.manager.ts:39](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/storage/src/storage.manager.ts#L39)

#### Parameters

##### driver?

[`StorageType`](../wiki/storage.Enumeration.StorageType)

#### Returns

[`StorageDriverContract`](../wiki/storage.Interface.StorageDriverContract)
