[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / DefaultEvent

# Class: DefaultEvent\<T\>

Defined in: [packages/es-cqrs/src/default-event.ts:16](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L16)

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

### T

`T`

## Implements

- [`Event`](../wiki/es-cqrs.Interface.Event)

## Constructors

### Constructor

> **new DefaultEvent**\<`T`\>(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`): `DefaultEvent`\<`T`\>

Defined in: [packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L17)

#### Parameters

##### aggregateId

`string`

##### aggregateType

`string`

##### revision

`number`

##### createdAt

`Date`

##### userId

`string`

##### data

`T`

##### customOptions?

[`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

#### Returns

`DefaultEvent`\<`T`\>

## Properties

### aggregateId

> `readonly` **aggregateId**: `string`

Defined in: [packages/es-cqrs/src/default-event.ts:18](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L18)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`aggregateId`](../wiki/es-cqrs.Interface.Event#aggregateid)

***

### aggregateType

> `readonly` **aggregateType**: `string`

Defined in: [packages/es-cqrs/src/default-event.ts:19](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L19)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`aggregateType`](../wiki/es-cqrs.Interface.Event#aggregatetype)

***

### createdAt

> `readonly` **createdAt**: `Date`

Defined in: [packages/es-cqrs/src/default-event.ts:21](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L21)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`createdAt`](../wiki/es-cqrs.Interface.Event#createdat)

***

### customOptions?

> `readonly` `optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

Defined in: [packages/es-cqrs/src/default-event.ts:24](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L24)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`customOptions`](../wiki/es-cqrs.Interface.Event#customoptions)

***

### data

> `readonly` **data**: `T`

Defined in: [packages/es-cqrs/src/default-event.ts:23](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L23)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`data`](../wiki/es-cqrs.Interface.Event#data)

***

### revision

> `readonly` **revision**: `number`

Defined in: [packages/es-cqrs/src/default-event.ts:20](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L20)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`revision`](../wiki/es-cqrs.Interface.Event#revision)

***

### userId

> `readonly` **userId**: `string`

Defined in: [packages/es-cqrs/src/default-event.ts:22](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/default-event.ts#L22)

#### Implementation of

[`Event`](../wiki/es-cqrs.Interface.Event).[`userId`](../wiki/es-cqrs.Interface.Event#userid)
