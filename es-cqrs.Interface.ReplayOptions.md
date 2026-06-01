[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ReplayOptions

# Interface: ReplayOptions

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:6](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L6)

Options to filter replayable events

Filters are applied with AND between them

## Properties

### aggregateId?

> `optional` **aggregateId**: `string`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:11](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L11)

***

### aggregateType?

> `optional` **aggregateType**: `string`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:12](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L12)

***

### eventName?

> `optional` **eventName**: `string`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:17](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L17)

***

### fromDate?

> `optional` **fromDate**: `Date`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:19](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L19)

Minimun date is epoch, filter is expected to be inclusive

***

### fromPosition?

> `optional` **fromPosition**: `number`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:8](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L8)

Minimun position is 1, filter is expected to be inclusive

***

### fromRevision?

> `optional` **fromRevision**: `number`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:14](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L14)

Minimun revision is 1, filter is expected to be inclusive

***

### pagingSize?

> `optional` **pagingSize**: `number`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:27](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L27)

If paging size is not given, the default is 1000

Please choose a number suitable for your application and DB

***

### toDate?

> `optional` **toDate**: `Date`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:21](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L21)

Maximum date is now, filter is expected to be inclusive

***

### toPosition?

> `optional` **toPosition**: `number`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:10](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L10)

Maximum position is MAX_INT, filter is expected to be inclusive

***

### toRevision?

> `optional` **toRevision**: `number`

Defined in: [packages/es-cqrs/src/event-store/replay-options.ts:16](https://github.com/sclable/nestjs-libs/blob/26a5b5d6b3b83280ebed7ab4ad78165016b61c8e/packages/es-cqrs/src/event-store/replay-options.ts#L16)

Maximum revision is MAX_INT, filter is expected to be inclusive
