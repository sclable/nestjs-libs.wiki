[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / Event

# Interface: Event

Defined in: [packages/es-cqrs/src/interfaces/event.ts:95](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L95)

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

## Extends

- `IEvent`

## Properties

### aggregateId

> **aggregateId**: `string`

Defined in: [packages/es-cqrs/src/interfaces/event.ts:96](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L96)

***

### aggregateType

> **aggregateType**: `string`

Defined in: [packages/es-cqrs/src/interfaces/event.ts:97](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L97)

***

### createdAt

> **createdAt**: `Date`

Defined in: [packages/es-cqrs/src/interfaces/event.ts:99](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L99)

***

### customOptions?

> `optional` **customOptions**: [`CustomEventOptions`](../wiki/es-cqrs.Interface.CustomEventOptions)

Defined in: [packages/es-cqrs/src/interfaces/event.ts:103](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L103)

***

### data

> **data**: `any`

Defined in: [packages/es-cqrs/src/interfaces/event.ts:102](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L102)

***

### revision

> **revision**: `number`

Defined in: [packages/es-cqrs/src/interfaces/event.ts:98](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L98)

***

### userId

> **userId**: `string`

Defined in: [packages/es-cqrs/src/interfaces/event.ts:100](https://github.com/sclable/nestjs-libs/blob/24aeff6a0655329f42a83f61554f883cab39e754/packages/es-cqrs/src/interfaces/event.ts#L100)
