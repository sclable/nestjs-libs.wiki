# Class: ReplayFinished

[es-cqrs](../wiki/es-cqrs).ReplayFinished

Last event appended to replay list

Implement a handler for this event to know when the replay actually finishes

## Hierarchy

- [`DefaultEvent`](../wiki/es-cqrs.DefaultEvent)\<`Record`\<`string`, `never`\>\>

  ↳ **`ReplayFinished`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.ReplayFinished#constructor)

### Properties

- [aggregateId](../wiki/es-cqrs.ReplayFinished#aggregateid)
- [aggregateType](../wiki/es-cqrs.ReplayFinished#aggregatetype)
- [createdAt](../wiki/es-cqrs.ReplayFinished#createdat)
- [customOptions](../wiki/es-cqrs.ReplayFinished#customoptions)
- [data](../wiki/es-cqrs.ReplayFinished#data)
- [revision](../wiki/es-cqrs.ReplayFinished#revision)
- [userId](../wiki/es-cqrs.ReplayFinished#userid)

## Constructors

### constructor

• **new ReplayFinished**(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`): [`ReplayFinished`](../wiki/es-cqrs.ReplayFinished)

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `aggregateType` | `string` |
| `revision` | `number` |
| `createdAt` | `Date` |
| `userId` | `string` |
| `data` | `Record`\<`string`, `never`\> |
| `customOptions?` | [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions) |

#### Returns

[`ReplayFinished`](../wiki/es-cqrs.ReplayFinished)

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[constructor](../wiki/es-cqrs.DefaultEvent#constructor)

#### Defined in

[packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L17)

## Properties

### aggregateId

• `Readonly` **aggregateId**: `string`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[aggregateId](../wiki/es-cqrs.DefaultEvent#aggregateid)

#### Defined in

[packages/es-cqrs/src/default-event.ts:18](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L18)

___

### aggregateType

• `Readonly` **aggregateType**: `string`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[aggregateType](../wiki/es-cqrs.DefaultEvent#aggregatetype)

#### Defined in

[packages/es-cqrs/src/default-event.ts:19](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L19)

___

### createdAt

• `Readonly` **createdAt**: `Date`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[createdAt](../wiki/es-cqrs.DefaultEvent#createdat)

#### Defined in

[packages/es-cqrs/src/default-event.ts:21](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L21)

___

### customOptions

• `Optional` `Readonly` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[customOptions](../wiki/es-cqrs.DefaultEvent#customoptions)

#### Defined in

[packages/es-cqrs/src/default-event.ts:24](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L24)

___

### data

• `Readonly` **data**: `Record`\<`string`, `never`\>

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[data](../wiki/es-cqrs.DefaultEvent#data)

#### Defined in

[packages/es-cqrs/src/default-event.ts:23](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L23)

___

### revision

• `Readonly` **revision**: `number`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[revision](../wiki/es-cqrs.DefaultEvent#revision)

#### Defined in

[packages/es-cqrs/src/default-event.ts:20](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L20)

___

### userId

• `Readonly` **userId**: `string`

#### Inherited from

[DefaultEvent](../wiki/es-cqrs.DefaultEvent).[userId](../wiki/es-cqrs.DefaultEvent#userid)

#### Defined in

[packages/es-cqrs/src/default-event.ts:22](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/default-event.ts#L22)
