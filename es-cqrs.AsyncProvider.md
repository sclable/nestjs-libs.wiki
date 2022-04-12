# Interface: AsyncProvider<T\>

[es-cqrs](../wiki/es-cqrs).AsyncProvider

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- `Pick`<`ModuleMetadata`, ``"imports"``\>

  ↳ **`AsyncProvider`**

## Table of contents

### Properties

- [inject](../wiki/es-cqrs.AsyncProvider#inject-1)
- [useClass](../wiki/es-cqrs.AsyncProvider#useclass-1)
- [useExisting](../wiki/es-cqrs.AsyncProvider#useexisting-1)

### Methods

- [useFactory](../wiki/es-cqrs.AsyncProvider#usefactory-1)

## Properties

### inject

• `Optional` **inject**: `any`[]

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:9](https://github.com/sclable/nestjs-libs/blob/1e555b5/packages/es-cqrs/src/interfaces/async-provider.ts#L9)

___

### useClass

• `Optional` **useClass**: `Type`<[`AsyncProviderFactory`](../wiki/es-cqrs.AsyncProviderFactory)<`T`\>\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:10](https://github.com/sclable/nestjs-libs/blob/1e555b5/packages/es-cqrs/src/interfaces/async-provider.ts#L10)

___

### useExisting

• `Optional` **useExisting**: `Type`<[`AsyncProviderFactory`](../wiki/es-cqrs.AsyncProviderFactory)<`T`\>\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:11](https://github.com/sclable/nestjs-libs/blob/1e555b5/packages/es-cqrs/src/interfaces/async-provider.ts#L11)

## Methods

### useFactory

▸ `Optional` **useFactory**(...`args`): `T` \| `Promise`<`T`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

`T` \| `Promise`<`T`\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:13](https://github.com/sclable/nestjs-libs/blob/1e555b5/packages/es-cqrs/src/interfaces/async-provider.ts#L13)
