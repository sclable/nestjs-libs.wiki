[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / CustomEventOptions

# Interface: CustomEventOptions

## Properties

### queueById?

> `optional` **queueById**: `string`

Custom ID to use for the event-handler queue

Useful to group together event-handlers that belong to different aggregates but depend on each other

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:7](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/es-cqrs/src/interfaces/custom-event-options.ts#L7)

***

### skipQueue?

> `optional` **skipQueue**: `boolean`

Skip the event-handler from queueing

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:10](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/es-cqrs/src/interfaces/custom-event-options.ts#L10)

***

### version?

> `optional` **version**: `number`

Version of the event

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:13](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/es-cqrs/src/interfaces/custom-event-options.ts#L13)
