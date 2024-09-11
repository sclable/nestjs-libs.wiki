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

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

## Properties

### id

> `readonly` **id**: `string`

#### Defined in

[packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/2f3d3503c803ba2a5f4b4ced6121dac3add7a940/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
