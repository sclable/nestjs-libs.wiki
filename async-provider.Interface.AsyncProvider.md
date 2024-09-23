[@sclable/nestjs-libs](../wiki/Home) / [async-provider](../wiki/async-provider) / AsyncProvider

# Interface: AsyncProvider\<T\>

ASync provider interface

## Extends

- `Pick`\<`ModuleMetadata`, `"imports"`\>

## Type Parameters

• **T**

## Properties

### inject?

> `optional` **inject**: (`string` \| `symbol` \| `Function` \| `Type`\<`any`\> \| `Abstract`\<`any`\>)[]

#### Defined in

[packages/async-provider/index.ts:11](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/async-provider/index.ts#L11)

***

### useClass?

> `optional` **useClass**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.Interface.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/async-provider/index.ts:12](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/async-provider/index.ts#L12)

***

### useExisting?

> `optional` **useExisting**: `Type`\<[`AsyncProviderFactory`](../wiki/async-provider.Interface.AsyncProviderFactory)\<`T`\>\>

#### Defined in

[packages/async-provider/index.ts:13](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/async-provider/index.ts#L13)

***

### useFactory()?

> `optional` **useFactory**: (...`args`) => `T`

#### Parameters

• ...**args**: `any`[]

#### Returns

`T`

#### Defined in

[packages/async-provider/index.ts:15](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/async-provider/index.ts#L15)
