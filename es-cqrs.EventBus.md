# Class: EventBus

[es-cqrs](../wiki/es-cqrs).EventBus

## Hierarchy

- `EventBus`<[`Event`](../wiki/es-cqrs.Event)\>

  ↳ **`EventBus`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.EventBus#constructor)

### Properties

- [limits](../wiki/es-cqrs.EventBus#limits)

### Methods

- [bind](../wiki/es-cqrs.EventBus#bind)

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

packages/es-cqrs/node_modules/@nestjs/cqrs/dist/event-bus.d.ts:15

## Properties

### limits

• `Private` **limits**: `Object` = `{}`

#### Index signature

▪ [key: `string`]: `LimitFunction`

#### Defined in

[packages/es-cqrs/src/rate-limited-event-bus.ts:19](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/rate-limited-event-bus.ts#L19)

## Methods

### bind

▸ **bind**(`handler`, `id`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `handler` | `IEventHandler`<[`Event`](../wiki/es-cqrs.Event)\> |
| `id` | `string` |

#### Returns

`void`

#### Overrides

EventBus.bind

#### Defined in

[packages/es-cqrs/src/rate-limited-event-bus.ts:21](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/rate-limited-event-bus.ts#L21)
