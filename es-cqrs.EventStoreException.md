# Class: EventStoreException

[es-cqrs](../wiki/es-cqrs).EventStoreException

General exception for event store related errors

## Hierarchy

- `Error`

  ↳ **`EventStoreException`**

  ↳↳ [`RevisionConflictException`](../wiki/es-cqrs.RevisionConflictException)

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.EventStoreException#constructor)

### Properties

- [info](../wiki/es-cqrs.EventStoreException#info)

## Constructors

### constructor

• **new EventStoreException**(`msg`, `info`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | `string` |
| `info` | `EventStoreExceptionInfo` |

#### Overrides

Error.constructor

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/d6abddb/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

## Properties

### info

• `Readonly` **info**: `EventStoreExceptionInfo`

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/d6abddb/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
