[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueMessage

# Interface: QueueMessage\<PayloadType\>

Defined in: [packages/queue/src/messages/queue.message.ts:1](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/queue/src/messages/queue.message.ts#L1)

## Type Parameters

### PayloadType

`PayloadType`

## Methods

### ack()

> **ack**(): `void`

Defined in: [packages/queue/src/messages/queue.message.ts:3](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/queue/src/messages/queue.message.ts#L3)

#### Returns

`void`

***

### getContent()

> **getContent**(): `PayloadType`

Defined in: [packages/queue/src/messages/queue.message.ts:2](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/queue/src/messages/queue.message.ts#L2)

#### Returns

`PayloadType`

***

### reject()

> **reject**(`queue`): `void`

Defined in: [packages/queue/src/messages/queue.message.ts:4](https://github.com/sclable/nestjs-libs/blob/d2198147baab6b640efc3904714b55d4abba939e/packages/queue/src/messages/queue.message.ts#L4)

#### Parameters

##### queue

`boolean`

#### Returns

`void`
