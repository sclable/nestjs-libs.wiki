# Interface: ReplayOptions

[es-cqrs](../wiki/es-cqrs).ReplayOptions

Options to filter replayable events

Filters are applied with AND between them

## Table of contents

### Properties

- [aggregateId](../wiki/es-cqrs.ReplayOptions#aggregateid)
- [aggregateType](../wiki/es-cqrs.ReplayOptions#aggregatetype)
- [eventName](../wiki/es-cqrs.ReplayOptions#eventname)
- [fromDate](../wiki/es-cqrs.ReplayOptions#fromdate)
- [fromPosition](../wiki/es-cqrs.ReplayOptions#fromposition)
- [fromRevision](../wiki/es-cqrs.ReplayOptions#fromrevision)
- [pagingSize](../wiki/es-cqrs.ReplayOptions#pagingsize)
- [toDate](../wiki/es-cqrs.ReplayOptions#todate)
- [toPosition](../wiki/es-cqrs.ReplayOptions#toposition)
- [toRevision](../wiki/es-cqrs.ReplayOptions#torevision)

## Properties

### aggregateId

• `Optional` **aggregateId**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:11](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L11)

___

### aggregateType

• `Optional` **aggregateType**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:12](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L12)

___

### eventName

• `Optional` **eventName**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:17](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L17)

___

### fromDate

• `Optional` **fromDate**: `Date`

Minimun date is epoch, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:19](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L19)

___

### fromPosition

• `Optional` **fromPosition**: `number`

Minimun position is 1, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:8](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L8)

___

### fromRevision

• `Optional` **fromRevision**: `number`

Minimun revision is 1, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:14](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L14)

___

### pagingSize

• `Optional` **pagingSize**: `number`

If paging size is not given, the default is 1000

Please choose a number suitable for your application and DB

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:27](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L27)

___

### toDate

• `Optional` **toDate**: `Date`

Maximum date is now, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:21](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L21)

___

### toPosition

• `Optional` **toPosition**: `number`

Maximum position is MAX_INT, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:10](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L10)

___

### toRevision

• `Optional` **toRevision**: `number`

Maximum revision is MAX_INT, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:16](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/replay-options.ts#L16)
