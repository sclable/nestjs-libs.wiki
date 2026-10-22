[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AggregateNotFoundException

# Class: AggregateNotFoundException

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:4](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L4)

Exception for missing aggregate

## Extends

- `Error`

## Constructors

### Constructor

> **new AggregateNotFoundException**(`id`): `AggregateNotFoundException`

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

#### Parameters

##### id

`string`

#### Returns

`AggregateNotFoundException`

#### Overrides

`Error.constructor`

## Properties

### id

> `readonly` **id**: `string`

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/a2d9dd4a36b5218e4b142866fdd229cdee12d07f/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
