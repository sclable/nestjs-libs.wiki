# Interface: ReplayOptions

[es-cqrs](../wiki/es-cqrs).ReplayOptions

Options to filter replayable events

Filters are applied with AND between them

## Table of contents

### Properties

- [aggregateId](../wiki/es-cqrs.ReplayOptions#aggregateid-1)
- [aggregateType](../wiki/es-cqrs.ReplayOptions#aggregatetype-1)
- [eventName](../wiki/es-cqrs.ReplayOptions#eventname-1)
- [fromDate](../wiki/es-cqrs.ReplayOptions#fromdate-1)
- [fromPosition](../wiki/es-cqrs.ReplayOptions#fromposition-1)
- [fromRevision](../wiki/es-cqrs.ReplayOptions#fromrevision-1)
- [pagingSize](../wiki/es-cqrs.ReplayOptions#pagingsize-1)
- [toDate](../wiki/es-cqrs.ReplayOptions#todate-1)
- [toPosition](../wiki/es-cqrs.ReplayOptions#toposition-1)
- [toRevision](../wiki/es-cqrs.ReplayOptions#torevision-1)

## Properties

### aggregateId

• `Optional` **aggregateId**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:11](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L11)

___

### aggregateType

• `Optional` **aggregateType**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:12](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L12)

___

### eventName

• `Optional` **eventName**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:17](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L17)

___

### fromDate

• `Optional` **fromDate**: `Date`

Minimun date is epoch, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:19](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L19)

___

### fromPosition

• `Optional` **fromPosition**: `number`

Minimun position is 1, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:8](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L8)

___

### fromRevision

• `Optional` **fromRevision**: `number`

Minimun revision is 1, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:14](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L14)

___

### pagingSize

• `Optional` **pagingSize**: `number`

If paging size is not given, the default is 1000

Please choose a number suitable for your application and DB

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:27](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L27)

___

### toDate

• `Optional` **toDate**: `Date`

Maximum date is now, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:21](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L21)

___

### toPosition

• `Optional` **toPosition**: `number`

Maximum position is MAX_INT, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:10](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L10)

___

### toRevision

• `Optional` **toRevision**: `number`

Maximum revision is MAX_INT, filter is expected to be inclusive

#### Defined in

[packages/es-cqrs/src/event-store/replay-options.ts:16](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/replay-options.ts#L16)
