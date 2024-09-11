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

[packages/queue/src/messages/queue.message.ts:3](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/queue/src/messages/queue.message.ts#L3)

***

### getContent()

> **getContent**(): `PayloadType`

#### Returns

`PayloadType`

#### Defined in

[packages/queue/src/messages/queue.message.ts:2](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/queue/src/messages/queue.message.ts#L2)

***

### reject()

> **reject**(`queue`): `void`

#### Parameters

• **queue**: `boolean`

#### Returns

`void`

#### Defined in

[packages/queue/src/messages/queue.message.ts:4](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/queue/src/messages/queue.message.ts#L4)
