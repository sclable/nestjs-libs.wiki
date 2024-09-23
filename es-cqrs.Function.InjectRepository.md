[@sclable/nestjs-libs](../wiki/Home) / [es-cqrs](../wiki/es-cqrs) / InjectRepository

# Function: InjectRepository()

> **InjectRepository**\<`T`\>(`aggregate`): `PropertyDecorator` & `ParameterDecorator`

Aggregate repository injector for command handlers

## Type Parameters

• **T** *extends* [`Aggregate`](../wiki/es-cqrs.Class.Aggregate)

## Parameters

• **aggregate**: [`AggregateConstructor`](../wiki/es-cqrs.TypeAlias.AggregateConstructor)\<`T`\>

## Returns

`PropertyDecorator` & `ParameterDecorator`

## Defined in

[packages/es-cqrs/src/decorators/inject-repository.decorator.ts:9](https://github.com/sclable/nestjs-libs/blob/e59f2ba6c29b25acb0e921b58540365770a624e3/packages/es-cqrs/src/decorators/inject-repository.decorator.ts#L9)
