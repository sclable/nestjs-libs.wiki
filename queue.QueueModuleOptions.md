# Interface: QueueModuleOptions

[queue](../wiki/queue).QueueModuleOptions

## Table of contents

### Properties

- [config](../wiki/queue.QueueModuleOptions#config)
- [type](../wiki/queue.QueueModuleOptions#type)

## Properties

### config

• **config**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `azure-service-bus?` | `AzureServiceBusAdapterOptions` |
| `dummy?` | `DummyAdapterOptions` |
| `inmemory?` | `Record`\<`string`, `unknown`\> |
| `rabbitmq?` | `RabbitmqAdapterOptions` |

#### Defined in

[packages/queue/src/interfaces/queue-module-options.interface.ts:10](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/queue/src/interfaces/queue-module-options.interface.ts#L10)

___

### type

• **type**: [`QueueType`](../wiki/queue.QueueType)

#### Defined in

[packages/queue/src/interfaces/queue-module-options.interface.ts:9](https://github.com/sclable/nestjs-libs/blob/b634832bb1f899ceda9b2443826f9dc818f382be/packages/queue/src/interfaces/queue-module-options.interface.ts#L9)
