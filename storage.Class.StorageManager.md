[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageManager

# Class: StorageManager

Defined in: [packages/storage/src/storage.manager.ts:23](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/storage/src/storage.manager.ts#L23)

Storage Manager Service

Inject it for

## Constructors

### Constructor

> **new StorageManager**(`storageModuleOptions`, `queueService`): `StorageManager`

Defined in: [packages/storage/src/storage.manager.ts:29](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/storage/src/storage.manager.ts#L29)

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

Defined in: [packages/storage/src/storage.manager.ts:39](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/storage/src/storage.manager.ts#L39)

#### Parameters

##### driver?

[`StorageType`](../wiki/storage.Enumeration.StorageType)

#### Returns

[`StorageDriverContract`](../wiki/storage.Interface.StorageDriverContract)
