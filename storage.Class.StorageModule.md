[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageModule

# Class: StorageModule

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

## Constructors

### new StorageModule()

> **new StorageModule**(): [`StorageModule`](../wiki/storage.Class.StorageModule)

#### Returns

[`StorageModule`](../wiki/storage.Class.StorageModule)

## Methods

### forRoot()

> `static` **forRoot**(`options`): `DynamicModule`

#### Parameters

• **options**: [`StorageModuleOptions`](../wiki/storage.Interface.StorageModuleOptions)

#### Returns

`DynamicModule`

#### Defined in

[packages/storage/src/storage.module.ts:42](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/storage/src/storage.module.ts#L42)

***

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`): `DynamicModule`

#### Parameters

• **asyncOptions**: `AsyncProvider`\<[`StorageModuleOptions`](../wiki/storage.Interface.StorageModuleOptions)\>

#### Returns

`DynamicModule`

#### Defined in

[packages/storage/src/storage.module.ts:54](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/storage/src/storage.module.ts#L54)
