[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreException

# Class: EventStoreException

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:12](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/es-cqrs/src/event-store/event-store.exception.ts#L12)

General exception for event store related errors

## Extends

- `Error`

## Extended by

- [`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

## Constructors

### Constructor

> **new EventStoreException**(`msg`, `info`): `EventStoreException`

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

#### Parameters

##### msg

`string`

##### info

`EventStoreExceptionInfo`

#### Returns

`EventStoreException`

#### Overrides

`Error.constructor`

## Properties

### info

> `readonly` **info**: `EventStoreExceptionInfo`

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
