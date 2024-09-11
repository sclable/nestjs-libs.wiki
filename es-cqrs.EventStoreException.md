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

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

## Properties

### info

• `Readonly` **info**: `EventStoreExceptionInfo`

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
