# Interface: AsyncProvider\<T\>

[async-provider](../wiki/async-provider).AsyncProvider

ASync provider interface

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- `Pick`\<`ModuleMetadata`, ``"imports"``\>

  ↳ **`AsyncProvider`**

## Table of contents

### Properties

- [inject](../wiki/async-provider.AsyncProvider#inject)
- [useClass](../wiki/async-provider.AsyncProvider#useclass)
- [useExisting](../wiki/async-provider.AsyncProvider#useexisting)
- [useFactory](../wiki/async-provider.AsyncProvider#usefactory)

## Properties

### inject

• `Optional` **inject**: (`string` \| `symbol` \| `Function` \| `Type`\<`any`\> \| `Abstract`\<`any`\>)[]

#### Defined in

[packages/async-provider/index.ts:11](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/async-provider/index.ts#L11)

___

### useClass

• `Optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/async-provider/index.ts:12](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/async-provider/index.ts#L12)

___

### useExisting

• `Optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/async-provider/index.ts:13](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/async-provider/index.ts#L13)

___

### useFactory

• `Optional` **useFactory**: (...`args`: `any`[]) => `T`

#### Type declaration

▸ (`...args`): `T`

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

`T`

#### Defined in

[packages/async-provider/index.ts:15](https://github.com/sclable/nestjs-libs/blob/1bcc4067ceffec12d6cfdeb467135560c68f0931/packages/async-provider/index.ts#L15)
