[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreException

# Class: EventStoreException

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:12](https://github.com/sclable/nestjs-libs/blob/813ed3fb9a968afaa455558fe3ab990d139be00f/packages/es-cqrs/src/event-store/event-store.exception.ts#L12)

General exception for event store related errors

## Extends

- `Error`

## Extended by

- [`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

## Constructors

### Constructor

> **new EventStoreException**(`msg`, `info`): `EventStoreException`

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/813ed3fb9a968afaa455558fe3ab990d139be00f/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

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

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/813ed3fb9a968afaa455558fe3ab990d139be00f/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
