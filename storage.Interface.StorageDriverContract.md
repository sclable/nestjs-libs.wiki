[@sclable/nestjs-libs](../wiki/Home) / [storage](../wiki/storage) / StorageDriverContract

# Interface: StorageDriverContract

## Methods

### createBucket()

> **createBucket**(`bucket`): `Promise`\<`void`\>

#### Parameters

• **bucket**: `string`

#### Returns

`Promise`\<`void`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:8](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L8)

***

### deleteObject()

> **deleteObject**(`bucket`, `id`): `Promise`\<`boolean`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

#### Returns

`Promise`\<`boolean`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:17](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L17)

***

### getDownloadUrl()

> **getDownloadUrl**(`bucket`, `id`, `filename`): `Promise`\<`string`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

• **filename**: `string`

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:19](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L19)

***

### getMetaData()

> **getMetaData**(`bucket`, `id`): `Promise`\<`null` \| `FileMetaData`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

#### Returns

`Promise`\<`null` \| `FileMetaData`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:18](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L18)

***

### getObject()

> **getObject**(`bucket`, `id`): `Promise`\<`Buffer`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

#### Returns

`Promise`\<`Buffer`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:15](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L15)

***

### getObjectStream()

> **getObjectStream**(`bucket`, `id`): `Promise`\<`ReadableStream`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

#### Returns

`Promise`\<`ReadableStream`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:16](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L16)

***

### getUploadUrl()

> **getUploadUrl**(`bucket`, `id`, `onUploaded`): `Promise`\<`string`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

• **onUploaded**

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:21](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L21)

***

### putObject()

> **putObject**(`bucket`, `id`, `content`, `metadata`?): `Promise`\<`string`\>

#### Parameters

• **bucket**: `string`

• **id**: `string`

• **content**: `Buffer` \| `Readable`

• **metadata?**: `FileMetaData`

#### Returns

`Promise`\<`string`\>

#### Defined in

[packages/storage/src/contracts/storage-driver.contract.ts:9](https://github.com/sclable/nestjs-libs/blob/c4ae80366cc944332826e51d4f5cc72fab3f6266/packages/storage/src/contracts/storage-driver.contract.ts#L9)
