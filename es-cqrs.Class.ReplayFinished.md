[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ReplayFinished

# Class: ReplayFinished

Defined in: [packages/es-cqrs/src/event-store/replay.service.ts:17](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/event-store/replay.service.ts#L17)

Last event appended to replay list

Implement a handler for this event to know when the replay actually finishes

## Extends

- [`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent)\<`Record`\<`string`, `never`\>\>

## Constructors

### Constructor

> **new ReplayFinished**(`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`): `ReplayFinished`

Defined in: [packages/es-cqrs/src/default-event.ts:17](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L17)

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

`ReplayFinished`

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`constructor`](../wiki/es-cqrs.Class.DefaultEvent#constructor)

## Properties

### aggregateId

> `readonly` **aggregateId**: `string`

Defined in: [packages/es-cqrs/src/default-event.ts:18](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L18)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`aggregateId`](../wiki/es-cqrs.Class.DefaultEvent#aggregateid)

***

### aggregateType

> `readonly` **aggregateType**: `string`

Defined in: [packages/es-cqrs/src/default-event.ts:19](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L19)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`aggregateType`](../wiki/es-cqrs.Class.DefaultEvent#aggregatetype)

***

### createdAt

> `readonly` **createdAt**: `Date`

Defined in: [packages/es-cqrs/src/default-event.ts:21](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L21)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`createdAt`](../wiki/es-cqrs.Class.DefaultEvent#createdat)

***

### customOptions?

> `readonly` `optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

Defined in: [packages/es-cqrs/src/default-event.ts:24](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L24)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`customOptions`](../wiki/es-cqrs.Class.DefaultEvent#customoptions)

***

### data

> `readonly` **data**: `T`

Defined in: [packages/es-cqrs/src/default-event.ts:23](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L23)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`data`](../wiki/es-cqrs.Class.DefaultEvent#data)

***

### revision

> `readonly` **revision**: `number`

Defined in: [packages/es-cqrs/src/default-event.ts:20](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L20)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`revision`](../wiki/es-cqrs.Class.DefaultEvent#revision)

***

### userId

> `readonly` **userId**: `string`

Defined in: [packages/es-cqrs/src/default-event.ts:22](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/default-event.ts#L22)

#### Inherited from

[`DefaultEvent`](../wiki/es-cqrs.Class.DefaultEvent).[`userId`](../wiki/es-cqrs.Class.DefaultEvent#userid)
