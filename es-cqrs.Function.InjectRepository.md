[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / InjectRepository

# Function: InjectRepository()

> **InjectRepository**\<`T`\>(`aggregate`): `PropertyDecorator` & `ParameterDecorator`

Defined in: [packages/es-cqrs/src/decorators/inject-repository.decorator.ts:9](https://github.com/sclable/nestjs-libs/blob/585d699ce0832c40f64ed8837e887bf9b7088228/packages/es-cqrs/src/decorators/inject-repository.decorator.ts#L9)

Aggregate repository injector for command handlers

## Type Parameters

### T

`T` *extends* [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

## Parameters

### aggregate

[`AggregateConstructor`](../wiki/es-cqrs.TypeAlias.AggregateConstructor)\<`T`\>

## Returns

`PropertyDecorator` & `ParameterDecorator`
