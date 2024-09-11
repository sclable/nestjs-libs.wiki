# Interface: AsyncProvider\<T\>

[es-cqrs](../wiki/es-cqrs).AsyncProvider

## Type parameters

| Name |
| :------ |
| `T` |

## Hierarchy

- `Pick`\<`ModuleMetadata`, ``"imports"``\>

  ↳ **`AsyncProvider`**

## Table of contents

### Properties

- [inject](../wiki/es-cqrs.AsyncProvider#inject)
- [useClass](../wiki/es-cqrs.AsyncProvider#useclass)
- [useExisting](../wiki/es-cqrs.AsyncProvider#useexisting)
- [useFactory](../wiki/es-cqrs.AsyncProvider#usefactory)

## Properties

### inject

• `Optional` **inject**: `any`[]

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:9](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/interfaces/async-provider.ts#L9)

___

### useClass

• `Optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:10](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/interfaces/async-provider.ts#L10)

___

### useExisting

• `Optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/es-cqrs.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:11](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/interfaces/async-provider.ts#L11)

___

### useFactory

• `Optional` **useFactory**: (...`args`: `any`[]) => `T` \| `Promise`\<`T`\>

#### Type declaration

▸ (`...args`): `T` \| `Promise`\<`T`\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `...args` | `any`[] |

##### Returns

`T` \| `Promise`\<`T`\>

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:13](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/interfaces/async-provider.ts#L13)
