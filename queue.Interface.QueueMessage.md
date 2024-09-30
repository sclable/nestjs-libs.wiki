[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueMessage

# Interface: QueueMessage\<PayloadType\>

## Type Parameters

• **PayloadType**

## Methods

### ack()

> **ack**(): `void`

#### Returns

`void`

#### Defined in

[packages/queue/src/messages/queue.message.ts:3](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/queue/src/messages/queue.message.ts#L3)

***

### getContent()

> **getContent**(): `PayloadType`

#### Returns

`PayloadType`

#### Defined in

[packages/queue/src/messages/queue.message.ts:2](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/queue/src/messages/queue.message.ts#L2)

***

### reject()

> **reject**(`queue`): `void`

#### Parameters

• **queue**: `boolean`

#### Returns

`void`

#### Defined in

[packages/queue/src/messages/queue.message.ts:4](https://github.com/sclable/nestjs-libs/blob/ba3cf907b71a1da141cc1ec9dad88cc9e1b11f65/packages/queue/src/messages/queue.message.ts#L4)
