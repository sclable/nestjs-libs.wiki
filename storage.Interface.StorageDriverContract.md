[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageDriverContract

# Interface: StorageDriverContract

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:7](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L7)

## Methods

### createBucket()

> **createBucket**(`bucket`): `Promise`\<`void`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:8](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L8)

#### Parameters

##### bucket

`string`

#### Returns

`Promise`\<`void`\>

***

### deleteObject()

> **deleteObject**(`bucket`, `id`): `Promise`\<`boolean`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:17](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L17)

#### Parameters

##### bucket

`string`

##### id

`string`

#### Returns

`Promise`\<`boolean`\>

***

### getDownloadUrl()

> **getDownloadUrl**(`bucket`, `id`, `filename`): `Promise`\<`string`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:19](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L19)

#### Parameters

##### bucket

`string`

##### id

`string`

##### filename

`string`

#### Returns

`Promise`\<`string`\>

***

### getMetaData()

> **getMetaData**(`bucket`, `id`): `Promise`\<`FileMetaData` \| `null`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:18](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L18)

#### Parameters

##### bucket

`string`

##### id

`string`

#### Returns

`Promise`\<`FileMetaData` \| `null`\>

***

### getObject()

> **getObject**(`bucket`, `id`): `Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:15](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L15)

#### Parameters

##### bucket

`string`

##### id

`string`

#### Returns

`Promise`\<`Buffer`\<`ArrayBufferLike`\>\>

***

### getObjectStream()

> **getObjectStream**(`bucket`, `id`): `Promise`\<`ReadableStream`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:16](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L16)

#### Parameters

##### bucket

`string`

##### id

`string`

#### Returns

`Promise`\<`ReadableStream`\>

***

### getUploadUrl()

> **getUploadUrl**(`bucket`, `id`, `onUploaded`): `Promise`\<`string`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:21](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L21)

#### Parameters

##### bucket

`string`

##### id

`string`

##### onUploaded

(`record`) => `void`

#### Returns

`Promise`\<`string`\>

***

### putObject()

> **putObject**(`bucket`, `id`, `content`, `metadata?`): `Promise`\<`string`\>

Defined in: [packages/storage/src/contracts/storage-driver.contract.ts:9](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/storage/src/contracts/storage-driver.contract.ts#L9)

#### Parameters

##### bucket

`string`

##### id

`string`

##### content

`Buffer`\<`ArrayBufferLike`\> | `Readable`

##### metadata?

`FileMetaData`

#### Returns

`Promise`\<`string`\>
