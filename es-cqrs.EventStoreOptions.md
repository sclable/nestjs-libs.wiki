# Interface: EventStoreOptions

[es-cqrs](../wiki/es-cqrs).EventStoreOptions

## Table of contents

### Properties

- [debug](../wiki/es-cqrs.EventStoreOptions#debug-1)
- [logging](../wiki/es-cqrs.EventStoreOptions#logging-1)
- [snapshotInterval](../wiki/es-cqrs.EventStoreOptions#snapshotinterval-1)

## Properties

### debug

• `Optional` **debug**: `boolean`

Enables logging of exceptions

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:20](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/es-cqrs/src/event-store/event-store-options.ts#L20)

___

### logging

• `Optional` **logging**: `boolean`

Enables logging to the @nestjs logger

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:15](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/es-cqrs/src/event-store/event-store-options.ts#L15)

___

### snapshotInterval

• `Optional` **snapshotInterval**: `number`

Default snapshot interval is **5** events by aggregate

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:10](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/es-cqrs/src/event-store/event-store-options.ts#L10)
