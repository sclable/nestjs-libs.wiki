[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / EventStoreOptions

# Interface: EventStoreOptions

## Properties

### debug?

> `optional` **debug**: `boolean`

Enables logging of exceptions

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:20](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/event-store/event-store-options.ts#L20)

***

### logging?

> `optional` **logging**: `boolean`

Enables logging to the `@nestjs` logger

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:15](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/event-store/event-store-options.ts#L15)

***

### snapshotInterval?

> `optional` **snapshotInterval**: `number`

Default snapshot interval is **5** events by aggregate

#### Defined in

[packages/es-cqrs/src/event-store/event-store-options.ts:10](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/es-cqrs/src/event-store/event-store-options.ts#L10)
