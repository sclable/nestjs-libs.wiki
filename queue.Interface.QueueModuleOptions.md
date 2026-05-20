[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueModuleOptions

# Interface: QueueModuleOptions

Defined in: [packages/queue/src/interfaces/queue-module-options.interface.ts:8](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/queue/src/interfaces/queue-module-options.interface.ts#L8)

## Properties

### config

> **config**: `object`

Defined in: [packages/queue/src/interfaces/queue-module-options.interface.ts:10](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/queue/src/interfaces/queue-module-options.interface.ts#L10)

#### azure-service-bus?

> `optional` **azure-service-bus**: `AzureServiceBusAdapterOptions`

#### dummy?

> `optional` **dummy**: `DummyAdapterOptions`

#### inmemory?

> `optional` **inmemory**: `Record`\<`string`, `unknown`\>

#### rabbitmq?

> `optional` **rabbitmq**: `RabbitmqAdapterOptions`

***

### type

> **type**: [`QueueType`](../wiki/queue.Enumeration.QueueType)

Defined in: [packages/queue/src/interfaces/queue-module-options.interface.ts:9](https://github.com/sclable/nestjs-libs/blob/ecd94e73c4655a103e24fbbf91d9e9e6cfbf880b/packages/queue/src/interfaces/queue-module-options.interface.ts#L9)
