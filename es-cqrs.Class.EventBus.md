[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventBus

# Class: EventBus

Rate-limited event bus that will put event handlers in a promise chain to avoid concurrency issues on the read side.

This is mainly because insert and update events can come one after another in a rapid succession (especially during
replay) and the insert does not finish before the updates, and nothing is updated in the end.

The rate-limiting is based on the aggregate ID.

*Note*: If an event-handler throws an error, the rest of them will work fine.

## Extends

- `EventBus`\<[`Event`](../wiki/es-cqrs.Interface.Event)\>

## Constructors

### new EventBus()

> **new EventBus**(`commandBus`, `moduleRef`, `unhandledExceptionBus`): [`EventBus`](../wiki/es-cqrs.Class.EventBus)

#### Parameters

• **commandBus**: `CommandBus`\<`ICommand`\>

• **moduleRef**: `ModuleRef`

• **unhandledExceptionBus**: `UnhandledExceptionBus`\<`ICommand` \| `IEvent`\>

#### Returns

[`EventBus`](../wiki/es-cqrs.Class.EventBus)

#### Inherited from

`EventBus<Event>.constructor`

#### Defined in

node\_modules/@nestjs/cqrs/dist/event-bus.d.ts:17

## Methods

### bind()

> **bind**(`handler`, `id`): `void`

#### Parameters

• **handler**: `IEventHandler`\<[`Event`](../wiki/es-cqrs.Interface.Event)\>

• **id**: `string`

#### Returns

`void`

#### Overrides

`EventBus.bind`

#### Defined in

[packages/es-cqrs/src/rate-limited-event-bus.ts:21](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/rate-limited-event-bus.ts#L21)
