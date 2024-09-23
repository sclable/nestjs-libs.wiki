[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / ReplayOptions

# Interface: ReplayOptions

Options to filter replayable events

Filters are applied with AND between them

## Properties

### aggregateId?

> `optional` **aggregateId**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:11](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L11)

***

### aggregateType?

> `optional` **aggregateType**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:12](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L12)

***

### eventName?

> `optional` **eventName**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:17](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L17)

***

### fromDate?

> `optional` **fromDate**: `Date`

Minimun date is epoch, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:19](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L19)

***

### fromPosition?

> `optional` **fromPosition**: `number`

Minimun position is 1, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:8](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L8)

***

### fromRevision?

> `optional` **fromRevision**: `number`

Minimun revision is 1, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:14](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L14)

***

### pagingSize?

> `optional` **pagingSize**: `number`

If paging size is not given, the default is 1000

Please choose a number suitable for your application and DB

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:27](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L27)

***

### toDate?

> `optional` **toDate**: `Date`

Maximum date is now, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:21](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L21)

***

### toPosition?

> `optional` **toPosition**: `number`

Maximum position is MAX_INT, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:10](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L10)

***

### toRevision?

> `optional` **toRevision**: `number`

Maximum revision is MAX_INT, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:16](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/event-store/replay-options.ts#L16)
