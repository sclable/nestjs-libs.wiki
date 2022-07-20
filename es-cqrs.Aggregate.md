# Class: Aggregate

[es-cqrs](../wiki/es-cqrs).Aggregate

## Hierarchy

- `AggregateRoot`<[`Event`](../wiki/es-cqrs.Event)\>

  ↳ **`Aggregate`**

## Implements

- `EventSourcedAggregate`

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.Aggregate#constructor)

### Properties

- [id](../wiki/es-cqrs.Aggregate#id)
- [revision](../wiki/es-cqrs.Aggregate#revision)
- [userId](../wiki/es-cqrs.Aggregate#userid)

### Methods

- [apply](../wiki/es-cqrs.Aggregate#apply)
- [applyEvent](../wiki/es-cqrs.Aggregate#applyevent)
- [getUncommittedEvents](../wiki/es-cqrs.Aggregate#getuncommittedevents)
- [uppedRevision](../wiki/es-cqrs.Aggregate#uppedrevision)

## Constructors

### constructor

• **new Aggregate**(`id`, `userId`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `userId` | `string` |

#### Overrides

AggregateRoot&lt;Event\&gt;.constructor

#### Defined in

[packages/es-cqrs/src/aggregate.ts:51](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L51)

## Properties

### id

• `Readonly` **id**: `string`

#### Implementation of

EventSourcedAggregate.id

#### Defined in

[packages/es-cqrs/src/aggregate.ts:51](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L51)

___

### revision

• **revision**: `number` = `0`

#### Implementation of

EventSourcedAggregate.revision

#### Defined in

[packages/es-cqrs/src/aggregate.ts:49](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L49)

___

### userId

• `Readonly` **userId**: `string`

#### Implementation of

EventSourcedAggregate.userId

#### Defined in

[packages/es-cqrs/src/aggregate.ts:51](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L51)

## Methods

### apply

▸ **apply**(`event`, `isFromHistory?`): `void`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `event` | [`Event`](../wiki/es-cqrs.Event) | `undefined` |
| `isFromHistory` | `boolean` | `false` |

#### Returns

`void`

#### Overrides

AggregateRoot.apply

#### Defined in

[packages/es-cqrs/src/aggregate.ts:59](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L59)

___

### applyEvent

▸ `Protected` **applyEvent**<`T`\>(`event`, `data`): `void`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`EventConstructor`](../wiki/es-cqrs#eventconstructor) |
| `data` | `T` |

#### Returns

`void`

#### Defined in

[packages/es-cqrs/src/aggregate.ts:80](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L80)

___

### getUncommittedEvents

▸ **getUncommittedEvents**(): [`Event`](../wiki/es-cqrs.Event)[]

#### Returns

[`Event`](../wiki/es-cqrs.Event)[]

#### Overrides

AggregateRoot.getUncommittedEvents

#### Defined in

[packages/es-cqrs/src/aggregate.ts:55](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L55)

___

### uppedRevision

▸ **uppedRevision**(): `number`

#### Returns

`number`

#### Defined in

[packages/es-cqrs/src/aggregate.ts:67](https://github.com/sclable/nestjs-libs/blob/40b1489/packages/es-cqrs/src/aggregate.ts#L67)
