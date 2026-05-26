[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / InjectRepository

# Function: InjectRepository()

> **InjectRepository**\<`T`\>(`aggregate`): `PropertyDecorator` & `ParameterDecorator`

Defined in: [packages/es-cqrs/src/decorators/inject-repository.decorator.ts:9](https://github.com/sclable/nestjs-libs/blob/5342c1b3d78d75f218fd420b1a753a23f149c11f/packages/es-cqrs/src/decorators/inject-repository.decorator.ts#L9)

Aggregate repository injector for command handlers

## Type Parameters

### T

`T` *extends* [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

## Parameters

### aggregate

[`AggregateConstructor`](../wiki/es-cqrs.TypeAlias.AggregateConstructor)\<`T`\>

## Returns

`PropertyDecorator` & `ParameterDecorator`
