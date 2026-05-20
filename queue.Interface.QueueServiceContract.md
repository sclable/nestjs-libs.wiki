[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueServiceContract

# Interface: QueueServiceContract

Defined in: [packages/queue/src/contracts/queue-service.contract.ts:3](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/queue/src/contracts/queue-service.contract.ts#L3)

## Methods

### addConsumer()

> **addConsumer**\<`PayloadType`\>(`queueName`, `consumer`): `Promise`\<`void`\>

Defined in: [packages/queue/src/contracts/queue-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/queue/src/contracts/queue-service.contract.ts#L5)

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

Defined in: [packages/queue/src/contracts/queue-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/eedef257ab11d6762c9a2e63d8407c1bd9cba24c/packages/queue/src/contracts/queue-service.contract.ts#L4)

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
