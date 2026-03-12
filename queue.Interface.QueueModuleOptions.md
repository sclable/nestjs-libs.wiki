[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueModuleOptions

# Interface: QueueModuleOptions

Defined in: [packages/queue/src/interfaces/queue-module-options.interface.ts:8](https://github.com/sclable/nestjs-libs/blob/ca743c2f4a54882893b50e22e030d185cb99df73/packages/queue/src/interfaces/queue-module-options.interface.ts#L8)

## Properties

### config

> **config**: `object`

Defined in: [packages/queue/src/interfaces/queue-module-options.interface.ts:10](https://github.com/sclable/nestjs-libs/blob/ca743c2f4a54882893b50e22e030d185cb99df73/packages/queue/src/interfaces/queue-module-options.interface.ts#L10)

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

Defined in: [packages/queue/src/interfaces/queue-module-options.interface.ts:9](https://github.com/sclable/nestjs-libs/blob/ca743c2f4a54882893b50e22e030d185cb99df73/packages/queue/src/interfaces/queue-module-options.interface.ts#L9)
