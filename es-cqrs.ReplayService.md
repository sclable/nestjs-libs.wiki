# Class: ReplayService

[es-cqrs](../wiki/es-cqrs).ReplayService

This service is used to replay events from the event store

Can be run in a separate script.

Example: `replay.ts`
```typescript
@EventHandler(ReplayFinished)
class ReplayFinishedHandler implements IEventHandler<ReplayFinished> {
  public handle() {
    console.log('Replay finished')
  }
}

@Module({
  imports: [
    ESCQRSModule.forRoot({...}),
    FeatureModule1,
    FeatureModule2,
  ],
})
class ResetAndReplayModule {}

async function run() {
  const app = await NestFactory.create(ResetAndReplayModule)
  await app.init()

  const replayService = app.get<ReplayService>(ReplayService)

  await replayService.replay()
  await app.close()
}

run()
```

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.ReplayService#constructor)

### Properties

- [eventBus](../wiki/es-cqrs.ReplayService#eventbus)
- [eventStore](../wiki/es-cqrs.ReplayService#eventstore)
- [logger](../wiki/es-cqrs.ReplayService#logger)
- [options](../wiki/es-cqrs.ReplayService#options)

### Methods

- [replay](../wiki/es-cqrs.ReplayService#replay)

## Constructors

### constructor

• **new ReplayService**(`eventStore`, `eventBus`, `logger`, `options`): [`ReplayService`](../wiki/es-cqrs.ReplayService)

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventStore` | [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider) |
| `eventBus` | [`EventBus`](../wiki/es-cqrs.EventBus) |
| `logger` | `Logger` |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) |

#### Returns

[`ReplayService`](../wiki/es-cqrs.ReplayService)

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:57](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/replay.service.ts#L57)

## Properties

### eventBus

• `Private` `Readonly` **eventBus**: [`EventBus`](../wiki/es-cqrs.EventBus)

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:59](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/replay.service.ts#L59)

___

### eventStore

• `Private` `Readonly` **eventStore**: [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:58](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/replay.service.ts#L58)

___

### logger

• `Private` `Readonly` **logger**: `Logger`

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:60](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/replay.service.ts#L60)

___

### options

• `Private` `Readonly` **options**: [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions)

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:61](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/replay.service.ts#L61)

## Methods

### replay

▸ **replay**(`replayOptions?`): `Promise`\<`number`\>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `replayOptions?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) | replay options |

#### Returns

`Promise`\<`number`\>

**`Retuns`**

number of events replayed

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:68](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/replay.service.ts#L68)
