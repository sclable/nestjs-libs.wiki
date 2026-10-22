[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / RevisionConflictException

# Class: RevisionConflictException

Defined in: [packages/es-cqrs/src/event-store/revision-conflict.exception.ts:6](https://github.com/sclable/nestjs-libs/blob/44721be2e0d2c98cf67a1664fb2458b8f83231fb/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L6)

Exception for missing aggregate

## Extends

- [`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException)

## Constructors

### Constructor

> **new RevisionConflictException**(`info`): `RevisionConflictException`

Defined in: [packages/es-cqrs/src/event-store/revision-conflict.exception.ts:7](https://github.com/sclable/nestjs-libs/blob/44721be2e0d2c98cf67a1664fb2458b8f83231fb/packages/es-cqrs/src/event-store/revision-conflict.exception.ts#L7)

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

Defined in: [packages/es-cqrs/src/event-store/event-store.exception.ts:15](https://github.com/sclable/nestjs-libs/blob/44721be2e0d2c98cf67a1664fb2458b8f83231fb/packages/es-cqrs/src/event-store/event-store.exception.ts#L15)

#### Inherited from

[`EventStoreException`](../wiki/es-cqrs.Class.EventStoreException).[`info`](../wiki/es-cqrs.Class.EventStoreException#info)
