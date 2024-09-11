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

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

## Properties

### id

• `Readonly` **id**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/90382b45ce8bd0cd356d5a214519f1f7d9cb4a3a/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
