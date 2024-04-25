# Class: AggregateNotFoundException

[es-cqrs](../wiki/es-cqrs).AggregateNotFoundException

Exception for missing aggregate

## Hierarchy

- `Error`

  ↳ **`AggregateNotFoundException`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.AggregateNotFoundException#constructor)

### Properties

- [id](../wiki/es-cqrs.AggregateNotFoundException#id)

## Constructors

### constructor

• **new AggregateNotFoundException**(`id`): [`AggregateNotFoundException`](../wiki/es-cqrs.AggregateNotFoundException)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Returns

[`AggregateNotFoundException`](../wiki/es-cqrs.AggregateNotFoundException)

#### Overrides

Error.constructor

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

## Properties

### id

• `Readonly` **id**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
