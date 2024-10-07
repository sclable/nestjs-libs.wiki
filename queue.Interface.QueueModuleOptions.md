[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueModuleOptions

# Interface: QueueModuleOptions

## Properties

### config

> **config**: `object`

#### azure-service-bus?

> `optional` **azure-service-bus**: `AzureServiceBusAdapterOptions`

#### dummy?

> `optional` **dummy**: `DummyAdapterOptions`

#### inmemory?

> `optional` **inmemory**: `Record`\<`string`, `unknown`\>

#### rabbitmq?

> `optional` **rabbitmq**: `RabbitmqAdapterOptions`

#### Defined in

[packages/queue/src/interfaces/queue-module-options.interface.ts:10](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/queue/src/interfaces/queue-module-options.interface.ts#L10)

***

### type

> **type**: [`QueueType`](../wiki/queue.Enumeration.QueueType)

#### Defined in

[packages/queue/src/interfaces/queue-module-options.interface.ts:9](https://github.com/sclable/nestjs-libs/blob/886988901685f39d2eb415bf3117e060672a7dbd/packages/queue/src/interfaces/queue-module-options.interface.ts#L9)
