[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ESCQRSModule

# Class: ESCQRSModule

Defined in: [packages/es-cqrs/src/es-cqrs.module.ts:122](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/es-cqrs.module.ts#L122)

The main module

In the root module import `ESCQRSModule.forRoot()`. By default the module will create an event store in memory
so provide database configuration as the second parameter for this module.

Example: `app.module.ts`
```typescript
import { ESCQRSModule, EventStoreOptions } from '@sclable/es-cqrs'

const eventStoreOptions: EventStoreOptions = {
  type: 'postgres',
  initOptions: {
    url: 'postgres://app:app@localhost/app',
    namespace: 'db_name',
  }
}

@Module({
  imports: [
    ESCQRSModule.forRoot(eventStoreOptions),
    MyModule,
  ]
})
export class AppModule {}
```

The module accepts options asyncronously as well from an options provider

Example: `app.module.ts`
```typescript
import { ESCQRSModule, EventStoreOptions } from '@sclable/es-cqrs'

@Module({
  imports: [
    ESCQRSModule.forRootAsync({
      inject: [GlobalOptionsProvider]
      useFactory: async (globalOptions: GlobalOptionsProvider) => {
        return await globalOptions.getEventStoreOptions()
      }
    }),
    MyModule,
  ]
})
export class AppModule {}
```

or an options factory

Example: `app.module.ts`
```typescript
import { ESCQRSModule, EventStoreOptions } from '@sclable/es-cqrs'

class OptionsFactory implements EventStoreOptionsFactory {
  public async createEventStoreOptions() {
    return {type: 'inmemory', logging: true}
  }
}

@Module({
  imports: [
    ESCQRSModule.forRootAsync({
      useClass: OptionsFactory
    }),
    MyModule,
  ]
})
export class AppModule {}
```

Import this module in a feature module to get access to the aggregate repositories. Gather the aggregates in an array of
`AggregateConstructor[]`.

Example: `aggregates/index.ts`
```typescript
import { AccountAggregate } from './account.aggregate'
import { UserAggregate } from './user.aggregate'
import { Aggregate, AggregateConstructor } from '@sclable/es-cqrs'

export const aggregates: AggregateConstructor[] = [AccountAggregate, UserAggregate]

export { AccountAggregate } from './account.aggregate'
export { UserAggregate } from './user.aggregate'
```

In order to handle commands and events add the handlers as providers to your feature module

Example: `my.module.ts`
```typescript
import { Module } from '@nestjs/common'
import { ReplayService, ESCQRSModule } from '@sclable/es-cqrs'
import { aggregates } from './aggregates'
import { commandHandlers } from './command-handlers'
import { eventHandlers } from './event-handlers'

@Module({
  imports: [
    ESCQRSModule.forFeature(aggregates)
  ],
  providers: [...commandHandlers, ...eventHandlers]
})
export class MyModule {}
```

## Constructors

### Constructor

> **new ESCQRSModule**(): `ESCQRSModule`

#### Returns

`ESCQRSModule`

## Methods

### forFeature()

> `static` **forFeature**\<`T`\>(`aggregates`): `DynamicModule`

Defined in: [packages/es-cqrs/src/es-cqrs.module.ts:143](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/es-cqrs.module.ts#L143)

#### Type Parameters

##### T

`T` *extends* [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

#### Parameters

##### aggregates

[`AggregateConstructor`](../wiki/es-cqrs.TypeAlias.AggregateConstructor)\<`T`\>[]

#### Returns

`DynamicModule`

***

### forRoot()

> `static` **forRoot**(`options`, `eventStoreProvider?`): `DynamicModule`

Defined in: [packages/es-cqrs/src/es-cqrs.module.ts:123](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/es-cqrs.module.ts#L123)

#### Parameters

##### options

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

##### eventStoreProvider?

[`AsyncProvider`](../wiki/es-cqrs.Interface.AsyncProvider)\<[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)\> = `InmemoryEventStoreProvider`

#### Returns

`DynamicModule`

***

### forRootAsync()

> `static` **forRootAsync**(`options`, `eventStoreProvider?`): `DynamicModule`

Defined in: [packages/es-cqrs/src/es-cqrs.module.ts:133](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/es-cqrs.module.ts#L133)

#### Parameters

##### options

[`AsyncProvider`](../wiki/es-cqrs.Interface.AsyncProvider)\<[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)\>

##### eventStoreProvider?

[`AsyncProvider`](../wiki/es-cqrs.Interface.AsyncProvider)\<[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)\> = `InmemoryEventStoreProvider`

#### Returns

`DynamicModule`
