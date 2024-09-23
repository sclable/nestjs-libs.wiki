[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / DefaultEvent

# Class: DefaultEvent\<T\>

Default [[Event]] implementation

Usage:
```typescript
interface EventData {
  param1: string,
  param2: number,
}

export class SomeEvent extends DefaultEvent<EventData> {}
```

## Extended by

- [`ReplayFinished`](../wiki/es-cqrs.Class.ReplayFinished)

## Type Parameters

• **T**

## Implements

- [`Event`](../wiki/es-cqrs.Interface.Event)

## Constructors

### new DefaultEvent()

> **new DefaultEvent**\<`T`\>(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions`?): [`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent)\<`T`\>

#### Parameters

• **aggregateId**: `string`

• **aggregateType**: `string`

• **revision**: `number`

• **createdAt**: `Date`

• **userId**: `string`

• **data**: `T`

• **customOptions?**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

#### Returns

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent)\<`T`\>

#### Defined in

[packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L17)

## Properties

### aggregateId

> `readonly` **aggregateId**: `string`

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`aggregateId`](../wiki/es-cqrs.Interface.Event#aggregateid)

#### Defined in

[packages/es-cqrs/src/default-event.ts:18](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L18)

***

### aggregateType

> `readonly` **aggregateType**: `string`

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`aggregateType`](../wiki/es-cqrs.Interface.Event#aggregatetype)

#### Defined in

[packages/es-cqrs/src/default-event.ts:19](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L19)

***

### createdAt

> `readonly` **createdAt**: `Date`

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`createdAt`](../wiki/es-cqrs.Interface.Event#createdat)

#### Defined in

[packages/es-cqrs/src/default-event.ts:21](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L21)

***

### customOptions?

> `readonly` `optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`customOptions`](../wiki/es-cqrs.Interface.Event#customoptions)

#### Defined in

[packages/es-cqrs/src/default-event.ts:24](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L24)

***

### data

> `readonly` **data**: `T`

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`data`](../wiki/es-cqrs.Interface.Event#data)

#### Defined in

[packages/es-cqrs/src/default-event.ts:23](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L23)

***

### revision

> `readonly` **revision**: `number`

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`revision`](../wiki/es-cqrs.Interface.Event#revision)

#### Defined in

[packages/es-cqrs/src/default-event.ts:20](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L20)

***

### userId

> `readonly` **userId**: `string`

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`userId`](../wiki/es-cqrs.Interface.Event#userid)

#### Defined in

[packages/es-cqrs/src/default-event.ts:22](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/default-event.ts#L22)
