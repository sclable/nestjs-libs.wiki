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

[packages/queue/src/contracts/queue-service.contract.ts:5](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/queue/src/contracts/queue-service.contract.ts#L5)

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

[packages/queue/src/contracts/queue-service.contract.ts:4](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/queue/src/contracts/queue-service.contract.ts#L4)
