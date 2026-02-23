[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreOptions

# Interface: EventStoreOptions

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:6](https://github.com/sclable/nestjs-libs/blob/d7dd7ed7a98c3a7cbcdc00d249221776271a868f/packages/es-cqrs/src/event-store/event-store-options.ts#L6)

## Properties

### debug?

> `optional` **debug**: `boolean`

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:20](https://github.com/sclable/nestjs-libs/blob/d7dd7ed7a98c3a7cbcdc00d249221776271a868f/packages/es-cqrs/src/event-store/event-store-options.ts#L20)

Enables logging of exceptions

***

### logging?

> `optional` **logging**: `boolean`

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:15](https://github.com/sclable/nestjs-libs/blob/d7dd7ed7a98c3a7cbcdc00d249221776271a868f/packages/es-cqrs/src/event-store/event-store-options.ts#L15)

Enables logging to the `@nestjs` logger

***

### snapshotInterval?

> `optional` **snapshotInterval**: `number`

Defined in: [packages/es-cqrs/src/event-store/event-store-options.ts:10](https://github.com/sclable/nestjs-libs/blob/d7dd7ed7a98c3a7cbcdc00d249221776271a868f/packages/es-cqrs/src/event-store/event-store-options.ts#L10)

Default snapshot interval is **5** events by aggregate
