[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / InjectRepository

# Function: InjectRepository()

> **InjectRepository**\<`T`\>(`aggregate`): `PropertyDecorator` & `ParameterDecorator`

Defined in: [packages/es-cqrs/src/decorators/inject-repository.decorator.ts:9](https://github.com/sclable/nestjs-libs/blob/e203e633c24a15cad5145d5790dc7de2126aa350/packages/es-cqrs/src/decorators/inject-repository.decorator.ts#L9)

Aggregate repository injector for command handlers

## Type Parameters

### T

`T` *extends* [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

## Parameters

### aggregate

[`AggregateConstructor`](../wiki/es-cqrs.TypeAlias.AggregateConstructor)\<`T`\>

## Returns

`PropertyDecorator` & `ParameterDecorator`
