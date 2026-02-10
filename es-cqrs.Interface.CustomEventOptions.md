[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / CustomEventOptions

# Interface: CustomEventOptions

Defined in: [packages/es-cqrs/src/interfaces/custom-event-options.ts:1](https://github.com/sclable/nestjs-libs/blob/dd24ad518c3d164328736a4e9ed9eb167c33ca56/packages/es-cqrs/src/interfaces/custom-event-options.ts#L1)

## Properties

### queueById?

> `optional` **queueById**: `string`

Defined in: [packages/es-cqrs/src/interfaces/custom-event-options.ts:7](https://github.com/sclable/nestjs-libs/blob/dd24ad518c3d164328736a4e9ed9eb167c33ca56/packages/es-cqrs/src/interfaces/custom-event-options.ts#L7)

Custom ID to use for the event-handler queue

Useful to group together event-handlers that belong to different aggregates but depend on each other

***

### skipQueue?

> `optional` **skipQueue**: `boolean`

Defined in: [packages/es-cqrs/src/interfaces/custom-event-options.ts:10](https://github.com/sclable/nestjs-libs/blob/dd24ad518c3d164328736a4e9ed9eb167c33ca56/packages/es-cqrs/src/interfaces/custom-event-options.ts#L10)

Skip the event-handler from queueing

***

### version?

> `optional` **version**: `number`

Defined in: [packages/es-cqrs/src/interfaces/custom-event-options.ts:13](https://github.com/sclable/nestjs-libs/blob/dd24ad518c3d164328736a4e9ed9eb167c33ca56/packages/es-cqrs/src/interfaces/custom-event-options.ts#L13)

Version of the event
