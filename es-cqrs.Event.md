# Interface: Event

[es-cqrs](../wiki/es-cqrs).Event

## Hierarchy

- `IEvent`

  ↳ **`Event`**

## Implemented by

- [`DefaultEvent`](../wiki/es-cqrs.DefaultEvent)

## Table of contents

### Properties

- [aggregateId](../wiki/es-cqrs.Event#aggregateid)
- [aggregateType](../wiki/es-cqrs.Event#aggregatetype)
- [createdAt](../wiki/es-cqrs.Event#createdat)
- [customOptions](../wiki/es-cqrs.Event#customoptions)
- [data](../wiki/es-cqrs.Event#data)
- [revision](../wiki/es-cqrs.Event#revision)
- [userId](../wiki/es-cqrs.Event#userid)

## Properties

### aggregateId

• **aggregateId**: `string`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:96](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L96)

___

### aggregateType

• **aggregateType**: `string`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:97](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L97)

___

### createdAt

• **createdAt**: `Date`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:99](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L99)

___

### customOptions

• `Optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:103](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L103)

___

### data

• **data**: `any`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:102](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L102)

___

### revision

• **revision**: `number`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:98](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L98)

___

### userId

• **userId**: `string`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:100](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/interfaces/event.ts#L100)
