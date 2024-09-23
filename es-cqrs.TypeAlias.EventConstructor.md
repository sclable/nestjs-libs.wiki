[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventConstructor

# Type Alias: EventConstructor()

> **EventConstructor**: (`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions`?) => [`Event`](../wiki/es-cqrs.Interface.Event)

Constructor signature used to reconstruct an [[Event]] instance from the event store

## Parameters

• **aggregateId**: `string`

• **aggregateType**: `string`

• **revision**: `number`

• **createdAt**: `Date`

• **userId**: `string`

• **data**: `any`

• **customOptions?**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

## Returns

[`Event`](../wiki/es-cqrs.Interface.Event)

## Defined in

[packages/es-cqrs/src/interfaces/event.ts:109](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/interfaces/event.ts#L109)
