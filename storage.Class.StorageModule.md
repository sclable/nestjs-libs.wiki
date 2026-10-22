[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageModule

# Class: StorageModule

Defined in: [packages/storage/src/storage.module.ts:41](https://github.com/sclable/nestjs-libs/blob/44721be2e0d2c98cf67a1664fb2458b8f83231fb/packages/storage/src/storage.module.ts#L41)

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

### Constructor

> **new StorageModule**(): `StorageModule`

#### Returns

`StorageModule`

## Methods

### forRoot()

> `static` **forRoot**(`options`): `DynamicModule`

Defined in: [packages/storage/src/storage.module.ts:42](https://github.com/sclable/nestjs-libs/blob/44721be2e0d2c98cf67a1664fb2458b8f83231fb/packages/storage/src/storage.module.ts#L42)

#### Parameters

##### options

[`StorageModuleOptions`](../wiki/storage.Interface.StorageModuleOptions)

#### Returns

`DynamicModule`

***

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`): `DynamicModule`

Defined in: [packages/storage/src/storage.module.ts:54](https://github.com/sclable/nestjs-libs/blob/44721be2e0d2c98cf67a1664fb2458b8f83231fb/packages/storage/src/storage.module.ts#L54)

#### Parameters

##### asyncOptions

`AsyncProvider`\<[`StorageModuleOptions`](../wiki/storage.Interface.StorageModuleOptions)\>

#### Returns

`DynamicModule`
