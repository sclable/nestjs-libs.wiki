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

[packages/queue/src/contracts/queue-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/queue/src/contracts/queue-service.contract.ts#L5)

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

[packages/queue/src/contracts/queue-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/queue/src/contracts/queue-service.contract.ts#L4)
