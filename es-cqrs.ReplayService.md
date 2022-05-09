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

- [constructor](../wiki/es-cqrs.ReplayService#constructor-1)

### Methods

- [replay](../wiki/es-cqrs.ReplayService#replay-1)

## Constructors

### constructor

• **new ReplayService**(`eventStore`, `eventBus`, `logger`, `options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventStore` | [`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider) |
| `eventBus` | [`EventBus`](../wiki/es-cqrs.EventBus) |
| `logger` | `Logger` |
| `options` | [`EventStoreOptions`](../wiki/es-cqrs.EventStoreOptions) |

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:57](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/es-cqrs/src/event-store/replay.service.ts#L57)

## Methods

### replay

▸ **replay**(`replayOptions?`): `Promise`<`number`\>

**`retuns`** number of events replayed

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `replayOptions?` | [`ReplayOptions`](../wiki/es-cqrs.ReplayOptions) | replay options |

#### Returns

`Promise`<`number`\>

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:68](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/es-cqrs/src/event-store/replay.service.ts#L68)
