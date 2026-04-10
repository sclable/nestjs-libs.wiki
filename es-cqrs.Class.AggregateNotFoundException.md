[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / AggregateNotFoundException

# Class: AggregateNotFoundException

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:4](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L4)

Exception for missing aggregate

## Extends

- `Error`

## Constructors

### Constructor

> **new AggregateNotFoundException**(`id`): `AggregateNotFoundException`

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)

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

Defined in: [packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts:5](https://github.com/sclable/nestjs-libs/blob/3c374251445c32e5a185b1fe4cef5facd8608761/packages/es-cqrs/src/event-store/aggregate-not-found.exception.ts#L5)
