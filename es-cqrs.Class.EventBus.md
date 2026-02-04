[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventBus

# Class: EventBus

Defined in: [packages/es-cqrs/src/rate-limited-event-bus.ts:18](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/es-cqrs/src/rate-limited-event-bus.ts#L18)

Rate-limited event bus that will put event handlers in a promise chain to avoid concurrency issues on the read side.

This is mainly because insert and update events can come one after another in a rapid succession (especially during
replay) and the insert does not finish before the updates, and nothing is updated in the end.

The rate-limiting is based on the aggregate ID.

*Note*: If an event-handler throws an error, the rest of them will work fine.

## Extends

- `EventBus`\<[`Event`](../wiki/es-cqrs.Interface.Event)\>

## Constructors

### Constructor

> **new EventBus**(`commandBus`, `moduleRef`, `unhandledExceptionBus`): `RateLimitedEventBus`

Defined in: node\_modules/@nestjs/cqrs/dist/event-bus.d.ts:17

#### Parameters

##### commandBus

`CommandBus`

##### moduleRef

`ModuleRef`

##### unhandledExceptionBus

`UnhandledExceptionBus`

#### Returns

`RateLimitedEventBus`

#### Inherited from

`EventBus<Event>.constructor`

## Methods

### bind()

> **bind**(`handler`, `id`): `void`

Defined in: [packages/es-cqrs/src/rate-limited-event-bus.ts:21](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/es-cqrs/src/rate-limited-event-bus.ts#L21)

#### Parameters

##### handler

`IEventHandler`\<[`Event`](../wiki/es-cqrs.Interface.Event)\>

##### id

`string`

#### Returns

`void`

#### Overrides

`EventBus.bind`
