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

• **new EventStoreException**(`msg`, `info`): [`EventStoreException`](../wiki/es-cqrs.EventStoreException)

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | `string` |
| `info` | `EventStoreExceptionInfo` |

#### Returns

[`EventStoreException`](../wiki/es-cqrs.EventStoreException)

#### Overrides

Error.constructor

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

## Properties

### info

• `Readonly` **info**: `EventStoreExceptionInfo`

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
