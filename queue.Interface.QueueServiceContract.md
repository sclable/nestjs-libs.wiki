[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueServiceContract

# Interface: QueueServiceContract

## Methods

### addConsumer()

> **addConsumer**\<`PayloadType`\>(`queueName`, `consumer`): `Promise`\<`void`\>

#### Type Parameters

• **PayloadType**

#### Parameters

• **queueName**: `string`

• **consumer**

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/queue/src/contracts/queue-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/queue/src/contracts/queue-service.contract.ts#L5)

***

### sendMessage()

> **sendMessage**\<`PayloadType`\>(`queueName`, `payload`): `Promise`\<`void`\>

#### Type Parameters

• **PayloadType**

#### Parameters

• **queueName**: `string`

• **payload**: `PayloadType`

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/queue/src/contracts/queue-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/queue/src/contracts/queue-service.contract.ts#L4)
