[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ReplayService

# Class: ReplayService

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

## Constructors

### new ReplayService()

> **new ReplayService**(`eventStore`, `eventBus`, `logger`, `options`): [`ReplayService`](../wiki/es-cqrs.Class.ReplayService)

#### Parameters

• **eventStore**: [`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)

• **eventBus**: [`EventBus`](../wiki/es-cqrs.Class.EventBus)

• **logger**: `Logger`

• **options**: [`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

#### Returns

[`ReplayService`](../wiki/es-cqrs.Class.ReplayService)

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:57](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/event-store/replay.service.ts#L57)

## Methods

### replay()

> **replay**(`replayOptions`?): `Promise`\<`number`\>

#### Parameters

• **replayOptions?**: [`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

replay options

#### Returns

`Promise`\<`number`\>

number of events replayed

#### Defined in

[packages/es-cqrs/src/event-store/replay.service.ts:68](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/event-store/replay.service.ts#L68)
