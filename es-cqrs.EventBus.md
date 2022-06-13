# Class: EventBus

[es-cqrs](../wiki/es-cqrs).EventBus

Rate-limited event bus that will put event handlers in a promise chain to avoid concurrency issues on the read side.

This is mainly because insert and update events can come one after another in a rapid succession (especially during
replay) and the insert does not finish before the updates, and nothing is updated in the end.

The rate-limiting is based on the aggregate ID.

*Note*: If an event-handler throws an error, the rest of them will work fine.

## Hierarchy

- `EventBus`<[`Event`](../wiki/es-cqrs.Event)\>

  ↳ **`EventBus`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.EventBus#constructor-1)

### Properties

- [limits](../wiki/es-cqrs.EventBus#limits-1)

### Methods

- [bind](../wiki/es-cqrs.EventBus#bind-1)

## Constructors

### constructor

• **new EventBus**(`commandBus`, `moduleRef`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `commandBus` | `CommandBus`<`ICommand`\> |
| `moduleRef` | `ModuleRef` |

#### Inherited from

EventBus<Event\>.constructor

#### Defined in

packages/es-cqrs/node_modules/@nestjs/cqrs/dist/event-bus.d.ts:14

## Properties

### limits

• `Private` **limits**: `Object` = `{}`

#### Index signature

▪ [key: `string`]: `LimitFunction`

#### Defined in

[packages/es-cqrs/src/rate-limited-event-bus.ts:19](https://github.com/sclable/nestjs-libs/blob/2cb62ce/packages/es-cqrs/src/rate-limited-event-bus.ts#L19)

## Methods

### bind

▸ **bind**(`handler`, `name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | `IEventHandler`<[`Event`](../wiki/es-cqrs.Event)\> |
| `name` | `string` |

#### Returns

`void`

#### Overrides

EventBus.bind

#### Defined in

[packages/es-cqrs/src/rate-limited-event-bus.ts:21](https://github.com/sclable/nestjs-libs/blob/2cb62ce/packages/es-cqrs/src/rate-limited-event-bus.ts#L21)
