# Class: DefaultEvent<T\>

[es-cqrs](../wiki/es-cqrs).DefaultEvent

Default [Event](../wiki/es-cqrs.Event) implementation

Usage:
```typescript
interface EventData {
  param1: string,
  param2: number,
}

export class SomeEvent extends DefaultEvent<EventData> {}
```

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- **`DefaultEvent`**

  ↳ [`ReplayFinished`](../wiki/es-cqrs.ReplayFinished)

## Implements

- [`Event`](../wiki/es-cqrs.Event)

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.DefaultEvent#constructor)

### Properties

- [aggregateId](../wiki/es-cqrs.DefaultEvent#aggregateid)
- [aggregateType](../wiki/es-cqrs.DefaultEvent#aggregatetype)
- [createdAt](../wiki/es-cqrs.DefaultEvent#createdat)
- [customOptions](../wiki/es-cqrs.DefaultEvent#customoptions)
- [data](../wiki/es-cqrs.DefaultEvent#data)
- [revision](../wiki/es-cqrs.DefaultEvent#revision)
- [userId](../wiki/es-cqrs.DefaultEvent#userid)

## Constructors

### constructor

• **new DefaultEvent**<`T`\>(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`)

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `aggregateType` | `string` |
| `revision` | `number` |
| `createdAt` | `Date` |
| `userId` | `string` |
| `data` | `T` |
| `customOptions?` | [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions) |

#### Defined in

[packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/75f716c/packages/es-cqrs/src/default-event.ts#L17)

## Properties

### aggregateId

• `Readonly` **aggregateId**: `string`

#### Implementation of

[Event](../wiki/es-cqrs.Event).[aggregateId](../wiki/es-cqrs.Event#aggregateid)

___

### aggregateType

• `Readonly` **aggregateType**: `string`

#### Implementation of

[Event](../wiki/es-cqrs.Event).[aggregateType](../wiki/es-cqrs.Event#aggregatetype)

___

### createdAt

• `Readonly` **createdAt**: `Date`

#### Implementation of

[Event](../wiki/es-cqrs.Event).[createdAt](../wiki/es-cqrs.Event#createdat)

___

### customOptions

• `Optional` `Readonly` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)

#### Implementation of

[Event](../wiki/es-cqrs.Event).[customOptions](../wiki/es-cqrs.Event#customoptions)

___

### data

• `Readonly` **data**: `T`

#### Implementation of

[Event](../wiki/es-cqrs.Event).[data](../wiki/es-cqrs.Event#data)

___

### revision

• `Readonly` **revision**: `number`

#### Implementation of

[Event](../wiki/es-cqrs.Event).[revision](../wiki/es-cqrs.Event#revision)

___

### userId

• `Readonly` **userId**: `string`

#### Implementation of

[Event](../wiki/es-cqrs.Event).[userId](../wiki/es-cqrs.Event#userid)
