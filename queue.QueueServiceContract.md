# Interface: QueueServiceContract

[queue](../wiki/queue).QueueServiceContract

## Table of contents

### Methods

- [addConsumer](../wiki/queue.QueueServiceContract#addconsumer)
- [sendMessage](../wiki/queue.QueueServiceContract#sendmessage)

## Methods

### addConsumer

▸ **addConsumer**\<`PayloadType`\>(`queueName`, `consumer`): `Promise`\<`void`\>

#### Type parameters

| Name |
| :------ |
| `PayloadType` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `queueName` | `string` |
| `consumer` | (`msg`: [`QueueMessage`](../wiki/queue.QueueMessage)\<`PayloadType`\>) => `void` \| `Promise`\<`void`\> |

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/queue/src/contracts/queue-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/contracts/queue-service.contract.ts#L5)

___

### sendMessage

▸ **sendMessage**\<`PayloadType`\>(`queueName`, `payload`): `Promise`\<`void`\>

#### Type parameters

| Name |
| :------ |
| `PayloadType` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `queueName` | `string` |
| `payload` | `PayloadType` |

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/queue/src/contracts/queue-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/contracts/queue-service.contract.ts#L4)
