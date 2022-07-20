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

• **new QueueModule**()

## Methods

### forRoot

▸ `Static` **forRoot**(`options`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`QueueModuleOptions`](../wiki/queue.QueueModuleOptions) |

#### Returns

`DynamicModule`

#### Defined in

[packages/queue/src/queue.module.ts:19](https://github.com/sclable/nestjs-libs/blob/6672929/packages/queue/src/queue.module.ts#L19)

___

### forRootAsync

▸ `Static` **forRootAsync**(`asyncOptions`): `DynamicModule`

#### Parameters

| Name | Type |
| :------ | :------ |
| `asyncOptions` | `AsyncProvider`<[`QueueModuleOptions`](../wiki/queue.QueueModuleOptions)\> |

#### Returns

`DynamicModule`

#### Defined in

[packages/queue/src/queue.module.ts:40](https://github.com/sclable/nestjs-libs/blob/6672929/packages/queue/src/queue.module.ts#L40)
