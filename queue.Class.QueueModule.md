[@sclable/nestjs-libs](../wiki/Home) / [queue](../wiki/queue) / QueueModule

# Class: QueueModule

Defined in: [packages/queue/src/queue.module.ts:18](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/queue/src/queue.module.ts#L18)

## Constructors

### Constructor

> **new QueueModule**(): `QueueModule`

#### Returns

`QueueModule`

## Methods

### forRoot()

> `static` **forRoot**(`options`): `DynamicModule`

Defined in: [packages/queue/src/queue.module.ts:19](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/queue/src/queue.module.ts#L19)

#### Parameters

##### options

[`QueueModuleOptions`](../wiki/queue.Interface.QueueModuleOptions)

#### Returns

`DynamicModule`

***

### forRootAsync()

> `static` **forRootAsync**(`asyncOptions`): `DynamicModule`

Defined in: [packages/queue/src/queue.module.ts:40](https://github.com/sclable/nestjs-libs/blob/41dd4e46e0ce2b5a628165ab91efc34dda9f02da/packages/queue/src/queue.module.ts#L40)

#### Parameters

##### asyncOptions

`AsyncProvider`\<[`QueueModuleOptions`](../wiki/queue.Interface.QueueModuleOptions)\>

#### Returns

`DynamicModule`
