[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ReplayFinished

# Class: ReplayFinished

Last event appended to replay list

Implement a handler for this event to know when the replay actually finishes

## Extends

- [`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent)\<`Record`\<`string`, `never`\>\>

## Constructors

### new ReplayFinished()

> **new ReplayFinished**(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions`?): [`ReplayFinished`](../wiki/es-cqrs.Class.ReplayFinished)

#### Parameters

• **aggregateId**: `string`

• **aggregateType**: `string`

• **revision**: `number`

• **createdAt**: `Date`

• **userId**: `string`

• **data**: `Record`\<`string`, `never`\>

• **customOptions?**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

#### Returns

[`ReplayFinished`](../wiki/es-cqrs.Class.ReplayFinished)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`constructor`](../wiki/es-cqrs.Class.DefaultEvent#constructors)

#### Defined in

[packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L17)

## Properties

### aggregateId

> `readonly` **aggregateId**: `string`

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`aggregateId`](../wiki/es-cqrs.Class.DefaultEvent#aggregateid)

#### Defined in

[packages/es-cqrs/src/default-event.ts:18](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L18)

***

### aggregateType

> `readonly` **aggregateType**: `string`

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`aggregateType`](../wiki/es-cqrs.Class.DefaultEvent#aggregatetype)

#### Defined in

[packages/es-cqrs/src/default-event.ts:19](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L19)

***

### createdAt

> `readonly` **createdAt**: `Date`

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`createdAt`](../wiki/es-cqrs.Class.DefaultEvent#createdat)

#### Defined in

[packages/es-cqrs/src/default-event.ts:21](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L21)

***

### customOptions?

> `readonly` `optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`customOptions`](../wiki/es-cqrs.Class.DefaultEvent#customoptions)

#### Defined in

[packages/es-cqrs/src/default-event.ts:24](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L24)

***

### data

> `readonly` **data**: `Record`\<`string`, `never`\>

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`data`](../wiki/es-cqrs.Class.DefaultEvent#data)

#### Defined in

[packages/es-cqrs/src/default-event.ts:23](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L23)

***

### revision

> `readonly` **revision**: `number`

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`revision`](../wiki/es-cqrs.Class.DefaultEvent#revision)

#### Defined in

[packages/es-cqrs/src/default-event.ts:20](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L20)

***

### userId

> `readonly` **userId**: `string`

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`userId`](../wiki/es-cqrs.Class.DefaultEvent#userid)

#### Defined in

[packages/es-cqrs/src/default-event.ts:22](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/default-event.ts#L22)
