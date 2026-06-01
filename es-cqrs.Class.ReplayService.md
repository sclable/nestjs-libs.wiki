[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ReplayService

# Class: ReplayService

Defined in: [packages/es-cqrs/src/event-store/replay.service.ts:56](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/es-cqrs/src/event-store/replay.service.ts#L56)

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

### Constructor

> **new ReplayService**(`eventStore`, `eventBus`, `logger`, `options`): `ReplayService`

Defined in: [packages/es-cqrs/src/event-store/replay.service.ts:57](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/es-cqrs/src/event-store/replay.service.ts#L57)

#### Parameters

##### eventStore

[`EventStoreProvider`](../wiki/es-cqrs.Interface.EventStoreProvider)

##### eventBus

[`EventBus`](../wiki/es-cqrs.Class.EventBus)

##### logger

`Logger`

##### options

[`EventStoreOptions`](../wiki/es-cqrs.Interface.EventStoreOptions)

#### Returns

`ReplayService`

## Methods

### replay()

> **replay**(`replayOptions?`): `Promise`\<`number`\>

Defined in: [packages/es-cqrs/src/event-store/replay.service.ts:68](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/es-cqrs/src/event-store/replay.service.ts#L68)

#### Parameters

##### replayOptions?

[`ReplayOptions`](../wiki/es-cqrs.Interface.ReplayOptions)

replay options

#### Returns

`Promise`\<`number`\>

number of events replayed
