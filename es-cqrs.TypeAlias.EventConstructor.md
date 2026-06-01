[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventConstructor

# Type Alias: EventConstructor()

> **EventConstructor** = (`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`) => [`Event`](../wiki/es-cqrs.Interface.Event)

Defined in: [packages/es-cqrs/src/interfaces/event.ts:109](https://github.com/sclable/nestjs-libs/blob/47c3bc398f19f6e97d0807f6956bdf52002bbcc9/packages/es-cqrs/src/interfaces/event.ts#L109)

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
