[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AggregateNotFoundException

# Class: AggregateNotFoundException

Exception for missing aggregate

## Extends

- `Error`

## Constructors

### new AggregateNotFoundException()

> **new AggregateNotFoundException**(`id`): [`AggregateNotFoundException`](../wiki/es-cqrs.Class.AggregateNotFoundException)

#### Parameters

• **id**: `string`

#### Returns

[`AggregateNotFoundException`](../wiki/es-cqrs.Class.AggregateNotFoundException)

#### Overrides

`Error.constructor`

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

## Properties

### id

> `readonly` **id**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/e633c771579a2d56103de3d378a0d62a08dc5400/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
