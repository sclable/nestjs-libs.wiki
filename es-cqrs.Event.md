# Interface: Event

[es-cqrs](../wiki/es-cqrs).Event

Event interface

In order for the event-store to replay your events implement the `Event` interface and create a constructor according
to [[EventConstructor]], or for conveniency extend the [[DefaultEvent]] class:
```typescript
constructor(
  public readonly aggregateId: string,
  public readonly aggregateType: string,
  public readonly revision: number,
  public readonly createdAt: Date,
  public readonly userId: string,
  public readonly data: {[key: string]: any}
)
```
It is recommended to define `data` as an interface with the event

Example:
```typescript
import { Event } from '@sclable/es-cqrs'

interface EventData {
  accountName: string,
  email: string,
  birthday: Date,
}

export class AccountCreatedEvent implements Event {
  public constructor(
    public readonly aggregateId: string,
    public readonly aggregateType: string,
    public readonly revision: number,
    public readonly createdAt: Date,
    public readonly userId: string,
    public readonly data: EventData,
  ) {}
}
```
To use [[CustomEventOptions]] define that as the forth parameter

Example:
```typescript
@EventForModule('MyModule')
export class AccountCreatedEvent implements Event {
  public constructor(
    public readonly aggregateId: string,
    public readonly aggregateType: string,
    public readonly revision: number,
    public readonly createdAt: Date,
    public readonly userId: string,
    public readonly data: EventData,
    public readonly custom: CustomEventOptions,
  ) {}
}
```

Or use it as a computed parameter

Example:
```typescript
@EventForModule('MyModule')
export class AccountCreatedEvent implements Event {
  public constructor(
    public readonly aggregateId: string,
    public readonly aggregateType: string,
    public readonly revision: number,
    public readonly createdAt: Date,
    public readonly userId: string,
    public readonly data: EventData,
    public readonly custom: CustomEventOptions = { queueById: data.customId }
  ) {}
}
```

To handle these events implement the `IEventHandler` interface.

Example:

```typescript
import { EventHandler, IEventHandler } from '@sclable/es-cqrs'
import { AccountCreatedEvent } from './events'

@EventHandler(AccountCreatedEvent)
export class AccountCreatedEventHandler implements IEventHandler<AccountCreatedEvent> {
  async handle(event: AccountCreatedEvent) {
    // do something (e.g. change DB, change view, emit to other type of listeners)
  }
}
```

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

[packages/es-cqrs/src/interfaces/event.ts:96](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L96)

___

### aggregateType

• **aggregateType**: `string`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:97](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L97)

___

### createdAt

• **createdAt**: `Date`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:99](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L99)

___

### customOptions

• `Optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:103](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L103)

___

### data

• **data**: `any`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:102](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L102)

___

### revision

• **revision**: `number`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:98](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L98)

___

### userId

• **userId**: `string`

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:100](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/interfaces/event.ts#L100)
