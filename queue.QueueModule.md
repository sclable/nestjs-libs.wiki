# Class: QueueModule

[queue](../wiki/queue).QueueModule

## Table of contents

### Constructors

- [constructor](../wiki/queue.QueueModule#constructor)

### Methods

- [forRoot](../wiki/queue.QueueModule#forroot)
- [forRootAsync](../wiki/queue.QueueModule#forrootasync)

## Constructors

### constructor

• **new QueueModule**(): [`QueueModule`](../wiki/queue.QueueModule)

#### Returns

[`QueueModule`](../wiki/queue.QueueModule)

## Methods

### forRoot

▸ **forRoot**(`options`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`QueueModuleOptions`](../wiki/queue.QueueModuleOptions) |

#### Returns

`DynamicModule`

#### Defined in

[packages/queue/src/queue.module.ts:19](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/queue/src/queue.module.ts#L19)

___

### forRootAsync

▸ **forRootAsync**(`asyncOptions`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `asyncOptions` | `AsyncProvider`\<[`QueueModuleOptions`](../wiki/queue.QueueModuleOptions)\> |

#### Returns

`DynamicModule`

#### Defined in

[packages/queue/src/queue.module.ts:40](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/queue/src/queue.module.ts#L40)
