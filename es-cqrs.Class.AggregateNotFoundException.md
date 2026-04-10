[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AggregateNotFoundException

# Class: AggregateNotFoundException

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:4](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L4)

Exception for missing aggregate

## Extends

- `Error`

## Constructors

### Constructor

> **new AggregateNotFoundException**(`id`): `AggregateNotFoundException`

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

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

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/1c446a0c1a55601a03e8237b3848b27c8ada6e63/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
