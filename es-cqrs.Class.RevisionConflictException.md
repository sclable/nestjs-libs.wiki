[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / RevisionConflictException

# Class: RevisionConflictException

Exception for missing aggregate

## Extends

- [`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException)

## Constructors

### new RevisionConflictException()

> **new RevisionConflictException**(`info`): [`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

#### Parameters

• **info**: `EventStoreExceptionInfo`

#### Returns

[`RevisionConflictException`](../wiki/es-cqrs.Class.RevisionConflictException)

#### Overrides

[`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException).[`constructor`](../wiki/es-cqrs.Class.EventStoreException#constructors)

#### Defined in

[packages/es-cqrs/src/event-store/revision-conflict.exception.ts:7](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L7)

## Properties

### info

> `readonly` **info**: `EventStoreExceptionInfo`

#### Inherited from

[`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException).[`info`](../wiki/es-cqrs.Class.EventStoreException#info)

#### Defined in

[packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/2e439d38e38d35da8df647929c4f029414e8dc91/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)
