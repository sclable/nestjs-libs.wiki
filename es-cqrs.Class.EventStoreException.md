[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreException

# Class: EventStoreException

General exception for event store related errors

## Extends

- `Error`

## Extended by

- [`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

## Constructors

### new EventStoreException()

> **new EventStoreException**(`msg`, `info`): [`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException)

#### Parameters

• **msg**: `string`

• **info**: `EventStoreExceptionInfo`

#### Returns

[`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException)

#### Overrides

`Error.constructor`

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

## Properties

### info

> `readonly` **info**: `EventStoreExceptionInfo`

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
