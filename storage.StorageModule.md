# Class: StorageModule

[storage](../wiki/storage).StorageModule

The main module
In the root module import `StorageModule.forRootAsync()`. The module only accepts async configuration options
so provide a factory for getting the configuration.

Example: `app.module.ts`
```typescript
import { Module } from '@nestjs/common'
import { ConfigService } from '@nestjs/config'
import { StorageModule, StorageModuleOptions, StorageType } from '@sclable/nestjs-storage'

@Module({
  imports: [
    // ...
    StorageModule.forRootAsync({
      useFactory: (config: ConfigService) => ({
        ...config.get<StorageModuleOptions>('storage', {
          defaultDriver: StorageType.DUMMY,
          config: {},
        }),
      }),
      inject: [ConfigService],
    }),
    // ...
  ],
})
export class AppModule {}
```

## Table of contents

### Constructors

- [constructor](../wiki/storage.StorageModule#constructor)

### Methods

- [createQueueServiceProvider](../wiki/storage.StorageModule#createqueueserviceprovider)
- [forRoot](../wiki/storage.StorageModule#forroot)
- [forRootAsync](../wiki/storage.StorageModule#forrootasync)

## Constructors

### constructor

• **new StorageModule**(): [`StorageModule`](../wiki/storage.StorageModule)

#### Returns

[`StorageModule`](../wiki/storage.StorageModule)

## Methods

### createQueueServiceProvider

▸ **createQueueServiceProvider**(): `Provider`\<`undefined` \| `QueueServiceContract`\>

#### Returns

`Provider`\<`undefined` \| `QueueServiceContract`\>

#### Defined in

[packages/storage/src/storage.module.ts:66](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.module.ts#L66)

___

### forRoot

▸ **forRoot**(`options`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`StorageModuleOptions`](../wiki/storage.StorageModuleOptions) |

#### Returns

`DynamicModule`

#### Defined in

[packages/storage/src/storage.module.ts:42](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.module.ts#L42)

___

### forRootAsync

▸ **forRootAsync**(`asyncOptions`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `asyncOptions` | `AsyncProvider`\<[`StorageModuleOptions`](../wiki/storage.StorageModuleOptions)\> |

#### Returns

`DynamicModule`

#### Defined in

[packages/storage/src/storage.module.ts:54](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/storage.module.ts#L54)
