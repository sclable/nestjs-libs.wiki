[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueMessage

# Interface: QueueMessage\<PayloadType\>

Defined in: [packages/queue/src/messages/queue.message.ts:1](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/queue/src/messages/queue.message.ts#L1)

## Type Parameters

### PayloadType

`PayloadType`

## Methods

### ack()

> **ack**(): `void`

Defined in: [packages/queue/src/messages/queue.message.ts:3](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/queue/src/messages/queue.message.ts#L3)

#### Returns

`void`

***

### getContent()

> **getContent**(): `PayloadType`

Defined in: [packages/queue/src/messages/queue.message.ts:2](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/queue/src/messages/queue.message.ts#L2)

#### Returns

`PayloadType`

***

### reject()

> **reject**(`queue`): `void`

Defined in: [packages/queue/src/messages/queue.message.ts:4](https://github.com/sclable/nestjs-libs/blob/9b911812c8cca0d3a133236e385a24a316a33fbd/packages/queue/src/messages/queue.message.ts#L4)

#### Parameters

##### queue

`boolean`

#### Returns

`void`
