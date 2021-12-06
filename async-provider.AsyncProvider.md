# Interface: AsyncProvider<T\>

[async-provider](../wiki/async-provider).AsyncProvider

ASync provider interface

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- `Pick`<`ModuleMetadata`, ``"imports"``\>

  ↳ **`AsyncProvider`**

## Table of contents

### Properties

- [inject](../wiki/async-provider.AsyncProvider#inject)
- [useClass](../wiki/async-provider.AsyncProvider#useclass)
- [useExisting](../wiki/async-provider.AsyncProvider#useexisting)

### Methods

- [useFactory](../wiki/async-provider.AsyncProvider#usefactory)

## Properties

### inject

• `Optional` **inject**: (`string` \| `symbol` \| `Function` \| `Type`<`any`\> \| `Abstract`<`any`\>)[]

#### Defined in

[packages/async-provider/index.ts:11](https://github.com/sclable/nestjs-libs/blob/c2999b7/packages/async-provider/index.ts#L11)

___

### useClass

• `Optional` **useClass**: `Type`<[`AsyncProviderFactory`](../wiki/async-provider.AsyncProviderFactory)<`T`\>\>

#### Defined in

[packages/async-provider/index.ts:12](https://github.com/sclable/nestjs-libs/blob/c2999b7/packages/async-provider/index.ts#L12)

___

### useExisting

• `Optional` **useExisting**: `Type`<[`AsyncProviderFactory`](../wiki/async-provider.AsyncProviderFactory)<`T`\>\>

#### Defined in

[packages/async-provider/index.ts:13](https://github.com/sclable/nestjs-libs/blob/c2999b7/packages/async-provider/index.ts#L13)

## Methods

### useFactory

▸ `Optional` **useFactory**(...`args`): `T`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

#### Returns

`T`

#### Defined in

[packages/async-provider/index.ts:15](https://github.com/sclable/nestjs-libs/blob/c2999b7/packages/async-provider/index.ts#L15)
