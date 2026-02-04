[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueServiceContract

# Interface: QueueServiceContract

Defined in: [packages/queue/src/contracts/queue-service.contract.ts:3](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/queue/src/contracts/queue-service.contract.ts#L3)

## Methods

### addConsumer()

> **addConsumer**\<`PayloadType`\>(`queueName`, `consumer`): `Promise`\<`void`\>

Defined in: [packages/queue/src/contracts/queue-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/queue/src/contracts/queue-service.contract.ts#L5)

#### Type Parameters

##### PayloadType

`PayloadType`

#### Parameters

##### queueName

`string`

##### consumer

(`msg`) => `void` \| `Promise`\<`void`\>

#### Returns

`Promise`\<`void`\>

***

### sendMessage()

> **sendMessage**\<`PayloadType`\>(`queueName`, `payload`): `Promise`\<`void`\>

Defined in: [packages/queue/src/contracts/queue-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/fc3ea3f82d6cbd70f4f3cd5695b83dadaa2b163a/packages/queue/src/contracts/queue-service.contract.ts#L4)

#### Type Parameters

##### PayloadType

`PayloadType`

#### Parameters

##### queueName

`string`

##### payload

`PayloadType`

#### Returns

`Promise`\<`void`\>
