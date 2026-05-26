[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueModule

# Class: QueueModule

Defined in: [packages/queue/src/queue.module.ts:18](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/queue/src/queue.module.ts#L18)

## Constructors

### Constructor

> **new QueueModule**(): `QueueModule`

#### Returns

`QueueModule`

## Methods

### forRoot()

> `static` **forRoot**(`options`): `DynamicModule`

Defined in: [packages/queue/src/queue.module.ts:19](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/queue/src/queue.module.ts#L19)

#### Parameters

##### options

[`QueueModuleOptions`](../wiki/queue.Interface.QueueModuleOptions)

#### Returns

`DynamicModule`

***

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`): `DynamicModule`

Defined in: [packages/queue/src/queue.module.ts:40](https://github.com/sclable/nestjs-libs/blob/e25acd7881966ada99fd526ccc80f3a5cbbddc94/packages/queue/src/queue.module.ts#L40)

#### Parameters

##### asyncOptions

`AsyncProvider`\<[`QueueModuleOptions`](../wiki/queue.Interface.QueueModuleOptions)\>

#### Returns

`DynamicModule`
