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

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

## Properties

### info

> `readonly` **info**: `EventStoreExceptionInfo`

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
