# Interface: QueueMessage\<PayloadType\>

[queue](../wiki/queue).QueueMessage

## Type parameters

| Name |
| :------ |
| `PayloadType` |

## Table of contents

### Methods

- [ack](../wiki/queue.QueueMessage#ack)
- [getContent](../wiki/queue.QueueMessage#getcontent)
- [reject](../wiki/queue.QueueMessage#reject)

## Methods

### ack

▸ **ack**(): `void`

#### Returns

`void`

#### Defined in

[packages/queue/src/messages/queue.message.ts:3](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/messages/queue.message.ts#L3)

___

### getContent

▸ **getContent**(): `PayloadType`

#### Returns

`PayloadType`

#### Defined in

[packages/queue/src/messages/queue.message.ts:2](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/messages/queue.message.ts#L2)

___

### reject

▸ **reject**(`queue`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `queue` | `boolean` |

#### Returns

`void`

#### Defined in

[packages/queue/src/messages/queue.message.ts:4](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/messages/queue.message.ts#L4)
