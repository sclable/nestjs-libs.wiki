[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / CustomEventOptions

# Interface: CustomEventOptions

## Properties

### queueById?

> `optional` **queueById**: `string`

Custom ID to use for the event-handler queue

Useful to group together event-handlers that belong to different aggregates but depend on each other

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:7](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/interfaces/custom-event-options.ts#L7)

***

### skipQueue?

> `optional` **skipQueue**: `boolean`

Skip the event-handler from queueing

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:10](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/interfaces/custom-event-options.ts#L10)

***

### version?

> `optional` **version**: `number`

Version of the event

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:13](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/interfaces/custom-event-options.ts#L13)
