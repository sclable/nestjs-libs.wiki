# Class: RevisionConflictException

[es-cqrs](../wiki/es-cqrs).RevisionConflictException

Exception for missing aggregate

## Hierarchy

- [`EventStoreException`](../wiki/es-cqrs.EventStoreException)

  ↳ **`RevisionConflictException`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.RevisionConflictException#constructor-1)

### Properties

- [info](../wiki/es-cqrs.RevisionConflictException#info-1)

## Constructors

### constructor

• **new RevisionConflictException**(`info`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | `EventStoreExceptionInfo` |

#### Overrides

[EventStoreException](../wiki/es-cqrs.EventStoreException).[constructor](../wiki/es-cqrs.EventStoreException#constructor-1)

#### Defined in

[packages/es-cqrs/src/event-store/revision-conflict.exception.ts:7](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L7)

## Properties

### info

• `Readonly` **info**: `EventStoreExceptionInfo`

#### Inherited from

[EventStoreException](../wiki/es-cqrs.EventStoreException).[info](../wiki/es-cqrs.EventStoreException#info-1)
