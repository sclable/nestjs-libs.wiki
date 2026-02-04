[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / RevisionConflictException

# Class: RevisionConflictException

Defined in: [packages/es-cqrs/src/event-store/revision-conflict.exception.ts:6](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L6)

Exception for missing aggregate

## Extends

- [`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException)

## Constructors

### Constructor

> **new RevisionConflictException**(`info`): `RevisionConflictException`

Defined in: [packages/es-cqrs/src/event-store/revision-conflict.exception.ts:7](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L7)

#### Parameters

##### info

`EventStoreExceptionInfo`

#### Returns

`RevisionConflictException`

#### Overrides

[`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException).[`constructor`](../wiki/es-cqrs.Class.EventStoreException#constructor)

## Properties

### info

> `readonly` **info**: `EventStoreExceptionInfo`

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:13](https://github.com/sclable/nestjs-libs/blob/2347fa766c86d7b7e78b4b598bb3d91ea990f9a5/packages/es-cqrs/src/event-store/event-store.exception.ts#L13)

#### Inherited from

[`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException).[`info`](../wiki/es-cqrs.Class.EventStoreException#info)
