# Class: Repository<T\>

[es-cqrs](../wiki/es-cqrs).Repository

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate) |

## Table of contents

### Methods

- [find](../wiki/es-cqrs.Repository#find)
- [persist](../wiki/es-cqrs.Repository#persist)

## Methods

### find

▸ **find**(`id`, `userId?`): `Promise`<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `userId?` | `string` |

#### Returns

`Promise`<`T`\>

#### Defined in

[packages/es-cqrs/src/repository.ts:43](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/repository.ts#L43)

___

### persist

▸ **persist**(`aggregate`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | `T` |

#### Returns

`Promise`<`void`\>

#### Defined in

[packages/es-cqrs/src/repository.ts:54](https://github.com/sclable/nestjs-libs/blob/6672929/packages/es-cqrs/src/repository.ts#L54)
