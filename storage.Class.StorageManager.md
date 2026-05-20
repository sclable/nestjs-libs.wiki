[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageManager

# Class: StorageManager

Defined in: [packages/storage/src/storage.manager.ts:23](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/storage/src/storage.manager.ts#L23)

Storage Manager Service

Inject it for

## Constructors

### Constructor

> **new StorageManager**(`storageModuleOptions`, `queueService`): `StorageManager`

Defined in: [packages/storage/src/storage.manager.ts:29](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/storage/src/storage.manager.ts#L29)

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

Defined in: [packages/storage/src/storage.manager.ts:39](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/storage/src/storage.manager.ts#L39)

#### Parameters

##### driver?

[`StorageType`](../wiki/storage.Enumeration.StorageType)

#### Returns

[`StorageDriverContract`](../wiki/storage.Interface.StorageDriverContract)
