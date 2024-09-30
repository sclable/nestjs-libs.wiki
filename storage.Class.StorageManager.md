[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageManager

# Class: StorageManager

Storage Manager Service

Inject it for

## Constructors

### new StorageManager()

> **new StorageManager**(`storageModuleOptions`, `queueService`): [`StorageManager`](../wiki/storage.Class.StorageManager)

#### Parameters

• **storageModuleOptions**: [`StorageModuleOptions`](../wiki/storage.Interface.StorageModuleOptions)

• **queueService**: `QueueServiceContract`

#### Returns

[`StorageManager`](../wiki/storage.Class.StorageManager)

#### Defined in

[packages/storage/src/storage.manager.ts:29](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/storage/src/storage.manager.ts#L29)

## Methods

### disk()

> **disk**(`driver`?): [`StorageDriverContract`](../wiki/storage.Interface.StorageDriverContract)

#### Parameters

• **driver?**: [`StorageType`](../wiki/storage.Enumeration.StorageType)

#### Returns

[`StorageDriverContract`](../wiki/storage.Interface.StorageDriverContract)

#### Defined in

[packages/storage/src/storage.manager.ts:39](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/storage/src/storage.manager.ts#L39)
