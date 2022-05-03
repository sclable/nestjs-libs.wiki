# Class: AggregateNotFoundException

[es-cqrs](../wiki/es-cqrs).AggregateNotFoundException

Exception for missing aggregate

## Hierarchy

- `Error`

  ↳ **`AggregateNotFoundException`**

## Table of contents

### Constructors

- [constructor](../wiki/es-cqrs.AggregateNotFoundException#constructor-1)

### Properties

- [id](../wiki/es-cqrs.AggregateNotFoundException#id-1)

## Constructors

### constructor

• **new AggregateNotFoundException**(`id`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |

#### Overrides

Error.constructor

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/fccf0f0/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

## Properties

### id

• `Readonly` **id**: `string`
