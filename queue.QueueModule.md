# Class: QueueModule

[queue](../wiki/queue).QueueModule

## Table of contents

### Constructors

- [constructor](../wiki/queue.QueueModule#constructor-1)

### Methods

- [forRoot](../wiki/queue.QueueModule#forroot-1)
- [forRootAsync](../wiki/queue.QueueModule#forrootasync-1)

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

[packages/queue/src/queue.module.ts:19](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/queue/src/queue.module.ts#L19)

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

[packages/queue/src/queue.module.ts:40](https://github.com/sclable/nestjs-libs/blob/178ec38/packages/queue/src/queue.module.ts#L40)
