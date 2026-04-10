[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventConstructor

# Type Alias: EventConstructor()

> **EventConstructor** = (`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`) => [`Event`](../wiki/es-cqrs.Interface.Event)

Defined in: [packages/es-cqrs/src/interfaces/event.ts:109](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/interfaces/event.ts#L109)

Constructor signature used to reconstruct an [[Event]] instance from the event store

## Parameters

### aggregateId

`string`

### aggregateType

`string`

### revision

`number`

### createdAt

`Date`

### userId

`string`

### data

`any`

### customOptions?

[`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

## Returns

[`Event`](../wiki/es-cqrs.Interface.Event)
