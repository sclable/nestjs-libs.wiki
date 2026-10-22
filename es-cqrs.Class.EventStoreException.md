[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreException

# Class: EventStoreException

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:12](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/es-cqrs/src/event-store/event-store.exception.ts#L12)

General exception for event store related errors

## Extends

- `Error`

## Extended by

- [`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

## Constructors

### Constructor

> **new EventStoreException**(`msg`, `info`): `EventStoreException`

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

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

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:15](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/es-cqrs/src/event-store/event-store.exception.ts#L15)
