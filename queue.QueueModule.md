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

[packages/queue/src/queue.module.ts:19](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/queue.module.ts#L19)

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

[packages/queue/src/queue.module.ts:40](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/queue/src/queue.module.ts#L40)
