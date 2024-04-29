# Class: RevisionConflictException

[es-cqrs](../wiki/es-cqrs).RevisionConflictException

Exception for missing aggregate

## Hierarchy

- [`EventStoreException`](../wiki/es-cqrs.EventStoreException)

  ↳ **`RevisionConflictException`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.RevisionConflictException#constructor)

### Properties

- [info](../wiki/es-cqrs.RevisionConflictException#info)

## Constructors

### constructor

• **new RevisionConflictException**(`info`): [`RevisionConflictException`](../wiki/es-cqrs.RevisionConflictException)

#### Parameters

| Name | Type |
| :------ | :------ |
| `info` | `EventStoreExceptionInfo` |

#### Returns

[`RevisionConflictException`](../wiki/es-cqrs.RevisionConflictException)

#### Overrides

[EventStoreException](../wiki/es-cqrs.EventStoreException).[constructor](../wiki/es-cqrs.EventStoreException#constructor)

#### Defined in

[packages/es-cqrs/src/event-store/revision-conflict.exception.ts:7](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L7)

## Properties

### info

• `Readonly` **info**: `EventStoreExceptionInfo`

#### Inherited from

[EventStoreException](../wiki/es-cqrs.EventStoreException).[info](../wiki/es-cqrs.EventStoreException#info)

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
