# Interface: StorageDriverContract

[storage](../wiki/storage).StorageDriverContract

## Table of contents

### Methods

- [createBucket](../wiki/storage.StorageDriverContract#createbucket)
- [deleteObject](../wiki/storage.StorageDriverContract#deleteobject)
- [getDownloadUrl](../wiki/storage.StorageDriverContract#getdownloadurl)
- [getMetaData](../wiki/storage.StorageDriverContract#getmetadata)
- [getObject](../wiki/storage.StorageDriverContract#getobject)
- [getObjectStream](../wiki/storage.StorageDriverContract#getobjectstream)
- [getUploadUrl](../wiki/storage.StorageDriverContract#getuploadurl)
- [putObject](../wiki/storage.StorageDriverContract#putobject)

## Methods

### createBucket

▸ **createBucket**(`bucket`): `Promise`\<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:8](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L8)

___

### deleteObject

▸ **deleteObject**(`bucket`, `id`): `Promise`\<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |

#### Returns

`Promise`\<`boolean`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:17](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L17)

___

### getDownloadUrl

▸ **getDownloadUrl**(`bucket`, `id`, `filename`): `Promise`\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |
| `filename` | `string` |

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:19](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L19)

___

### getMetaData

▸ **getMetaData**(`bucket`, `id`): `Promise`\<``null`` \| `FileMetaData`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |

#### Returns

`Promise`\<``null`` \| `FileMetaData`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:18](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L18)

___

### getObject

▸ **getObject**(`bucket`, `id`): `Promise`\<`Buffer`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |

#### Returns

`Promise`\<`Buffer`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:15](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L15)

___

### getObjectStream

▸ **getObjectStream**(`bucket`, `id`): `Promise`\<`ReadableStream`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |

#### Returns

`Promise`\<`ReadableStream`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:16](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L16)

___

### getUploadUrl

▸ **getUploadUrl**(`bucket`, `id`, `onUploaded`): `Promise`\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |
| `onUploaded` | (`record`: `any`) => `void` |

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:21](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L21)

___

### putObject

▸ **putObject**(`bucket`, `id`, `content`, `metadata?`): `Promise`\<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `bucket` | `string` |
| `id` | `string` |
| `content` | `Buffer` \| `Readable` |
| `metadata?` | `FileMetaData` |

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:9](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/storage/src/contracts/storage-driver.contract.ts#L9)
