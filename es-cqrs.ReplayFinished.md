# Class: ReplayFinished

[es-cqrs](../wiki/es-cqrs).ReplayFinished

Last event appended to replay list

Implement a handler for this event to know when the replay actually finishes

## Hierarchy

- [`DefaultEvent`](../wiki/es-cqrs.DefaultEvent)<`Record`<`string`, `never`\>\>

  ↳ **`ReplayFinished`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.ReplayFinished#constructor-1)

### Properties

- [aggregateId](../wiki/es-cqrs.ReplayFinished#aggregateid-1)
- [aggregateType](../wiki/es-cqrs.ReplayFinished#aggregatetype-1)
- [createdAt](../wiki/es-cqrs.ReplayFinished#createdat-1)
- [customOptions](../wiki/es-cqrs.ReplayFinished#customoptions-1)
- [data](../wiki/es-cqrs.ReplayFinished#data-1)
- [revision](../wiki/es-cqrs.ReplayFinished#revision-1)
- [userId](../wiki/es-cqrs.ReplayFinished#userid-1)

## Constructors

### constructor

• **new ReplayFinished**(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `aggregateType` | `string` |
| `revision` | `number` |
| `createdAt` | `Date` |
| `userId` | `string` |
| `data` | `Record`<`string`, `never`\> |
| `customOptions?` | [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions) |

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[constructor](../wiki/es-cqrs.DefaultEvent#constructor-1)

#### Defined in

[packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/72d511f/packages/es-cqrs/src/default-event.ts#L17)

## Properties

### aggregateId

• `Readonly` **aggregateId**: `string`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[aggregateId](../wiki/es-cqrs.DefaultEvent#aggregateid-1)

___

### aggregateType

• `Readonly` **aggregateType**: `string`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[aggregateType](../wiki/es-cqrs.DefaultEvent#aggregatetype-1)

___

### createdAt

• `Readonly` **createdAt**: `Date`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[createdAt](../wiki/es-cqrs.DefaultEvent#createdat-1)

___

### customOptions

• `Optional` `Readonly` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[customOptions](../wiki/es-cqrs.DefaultEvent#customoptions-1)

___

### data

• `Readonly` **data**: `Record`<`string`, `never`\>

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[data](../wiki/es-cqrs.DefaultEvent#data-1)

___

### revision

• `Readonly` **revision**: `number`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[revision](../wiki/es-cqrs.DefaultEvent#revision-1)

___

### userId

• `Readonly` **userId**: `string`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[userId](../wiki/es-cqrs.DefaultEvent#userid-1)
