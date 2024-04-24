# Interface: EventStoreOptions

[es-cqrs](../wiki/es-cqrs).EventStoreOptions

## Table of contents

### Properties

- [debug](../wiki/es-cqrs.EventStoreOptions#debug)
- [logging](../wiki/es-cqrs.EventStoreOptions#logging)
- [snapshotInterval](../wiki/es-cqrs.EventStoreOptions#snapshotinterval)

## Properties

### debug

• `Optional` **debug**: `boolean`

Enables logging of exceptions

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:20](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/event-store/event-store-options.ts#L20)

___

### logging

• `Optional` **logging**: `boolean`

Enables logging to the

**`Nestjs`**

logger

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:15](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/event-store/event-store-options.ts#L15)

___

### snapshotInterval

• `Optional` **snapshotInterval**: `number`

Default snapshot interval is **5** events by aggregate

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:10](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/event-store/event-store-options.ts#L10)
