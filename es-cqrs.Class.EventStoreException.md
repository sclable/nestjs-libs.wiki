[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreException

# Class: EventStoreException

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:12](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/event-store/event-store.exception.ts#L12)

General exception for event store related errors

## Extends

- `Error`

## Extended by

- [`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

## Constructors

### Constructor

> **new EventStoreException**(`msg`, `info`): `EventStoreException`

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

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

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
