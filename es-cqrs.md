# Module: es-cqrs

## Table of contents

### Classes

- [Aggregate](../wiki/es-cqrs.Aggregate)
- [AggregateNotFoundException](../wiki/es-cqrs.AggregateNotFoundException)
- [DefaultEvent](../wiki/es-cqrs.DefaultEvent)
- [ESCQRSModule](../wiki/es-cqrs.ESCQRSModule)
- [EventBus](../wiki/es-cqrs.EventBus)
- [EventStoreException](../wiki/es-cqrs.EventStoreException)
- [InmemoryEventStore](../wiki/es-cqrs.InmemoryEventStore)
- [ReplayFinished](../wiki/es-cqrs.ReplayFinished)
- [ReplayService](../wiki/es-cqrs.ReplayService)
- [Repository](../wiki/es-cqrs.Repository)
- [RevisionConflictException](../wiki/es-cqrs.RevisionConflictException)

### Interfaces

- [AsyncProvider](../wiki/es-cqrs.AsyncProvider)
- [AsyncProviderFactory](../wiki/es-cqrs.AsyncProviderFactory)
- [CustomEventOptions](../wiki/es-cqrs.CustomEventOptions)
- [Event](../wiki/es-cqrs.Event)
- [EventStoreAsyncOptions](../wiki/es-cqrs.EventStoreAsyncOptions)
- [EventStoreOptions](../wiki/es-cqrs.EventStoreOptions)
- [EventStoreOptionsFactory](../wiki/es-cqrs.EventStoreOptionsFactory)
- [EventStoreProvider](../wiki/es-cqrs.EventStoreProvider)
- [EventStoreProviderFactory](../wiki/es-cqrs.EventStoreProviderFactory)
- [ReplayOptions](../wiki/es-cqrs.ReplayOptions)

### Type Aliases

- [AggregateConstructor](../wiki/es-cqrs#aggregateconstructor-1)
- [Command](../wiki/es-cqrs#command-1)
- [EventConstructor](../wiki/es-cqrs#eventconstructor-1)

### Variables

- [InmemoryEventStoreProvider](../wiki/es-cqrs#inmemoryeventstoreprovider-1)

### Functions

- [EventSourcableAggregate](../wiki/es-cqrs#eventsourcableaggregate-1)
- [InjectRepository](../wiki/es-cqrs#injectrepository-1)
- [createAsyncProvider](../wiki/es-cqrs#createasyncprovider-1)
- [createAsyncProviders](../wiki/es-cqrs#createasyncproviders-1)

## Type Aliases

### AggregateConstructor

Ƭ **AggregateConstructor**<`T`\>: (`id`: `string`, `userId`: `string`) => `T`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate) |

#### Type declaration

• (`id`, `userId`)

##### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `userId` | `string` |

#### Defined in

[packages/es-cqrs/src/aggregate.ts:94](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/aggregate.ts#L94)

___

### Command

Ƭ **Command**: `INestCommand`

Command interface

Implement this to create unique commands. There is no restriction on what the command class can have.

Example:
```typescript
import { Command } from '@sclable/es-cqrs'
import { v4 } from 'uuid'

export class CreateAccountCommand implements Command {}

export class AccountNameChangeCommand implements Command {
  public constructor(public readonly id: string, public readonly name: string) {}
}
```

To handle these commands implement the `ICommandHandler` interface so that it finds or creates the needed aggregate,
call the modifying method that will create the event and persist the aggregate in the repository. The `resolve`
method should return the object needed for this command to finish (usually an ID).

Example:
```typescript
import { CommandHandler, ICommandHandler, InjectRepository, Repository } from '@sclable/es-cqrs'
import { AccountNameChangeCommand } from './commands'
import { AccountAggregate } from './aggregates'

@CommandHandler(AccountNameChangeCommand)
export class SomeCommandHandler implements ICommandHandler<AccountNameChangeCommand> {

  public constructor(@InjectRepository(AccountAggregate) private readonly repo: Repository<AccountAggregate>) {}

  async execute(command: AccountNameChangeCommand): Promise<any> {
    const agg = await this.repo.find(command.id)
    agg.changeName(command.name)
    return this.repo.persist(agg)
  }
}
```

#### Defined in

[packages/es-cqrs/src/interfaces/command.ts:43](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/interfaces/command.ts#L43)

___

### EventConstructor

Ƭ **EventConstructor**: (`aggregateId`: `string`, `aggregateType`: `string`, `revision`: `number`, `createdAt`: `Date`, `userId`: `string`, `data`: `any`, `customOptions?`: [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions)) => [`Event`](../wiki/es-cqrs.Event)

#### Type declaration

• (`aggregateId`, `aggregateType`, `revision`, `createdAt`, `userId`, `data`, `customOptions?`)

Constructor signature used to reconstruct an [Event](../wiki/es-cqrs.Event) instance from the event store

##### Parameters

| Name | Type |
| :------ | :------ |
| `aggregateId` | `string` |
| `aggregateType` | `string` |
| `revision` | `number` |
| `createdAt` | `Date` |
| `userId` | `string` |
| `data` | `any` |
| `customOptions?` | [`CustomEventOptions`](../wiki/es-cqrs.CustomEventOptions) |

#### Defined in

[packages/es-cqrs/src/interfaces/event.ts:109](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/interfaces/event.ts#L109)

## Variables

### InmemoryEventStoreProvider

• `Const` **InmemoryEventStoreProvider**: [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<[`EventStoreProvider`](../wiki/es-cqrs.EventStoreProvider)\>

#### Defined in

[packages/es-cqrs/src/event-store/inmemory-event-store.ts:98](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/event-store/inmemory-event-store.ts#L98)

## Functions

### EventSourcableAggregate

▸ **EventSourcableAggregate**(...`events`): `ClassDecorator`

Decorator to define events that can affect the aggregate

#### Parameters

| Name | Type |
| :------ | :------ |
| `...events` | [`EventConstructor`](../wiki/es-cqrs#eventconstructor-1)[] |

#### Returns

`ClassDecorator`

#### Defined in

[packages/es-cqrs/src/decorators/event-sourcable-aggregate.decorator.ts:7](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/decorators/event-sourcable-aggregate.decorator.ts#L7)

___

### InjectRepository

▸ **InjectRepository**<`T`\>(`aggregate`): (`target`: `object`, `key`: `string` \| `symbol`, `index?`: `number`) => `void`

Aggregate repository injector for command handlers

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`Aggregate`](../wiki/es-cqrs.Aggregate)<`T`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `aggregate` | [`AggregateConstructor`](../wiki/es-cqrs#aggregateconstructor-1)<`T`\> |

#### Returns

`fn`

▸ (`target`, `key`, `index?`): `void`

Decorator that marks a constructor parameter as a target for
[Dependency Injection (DI)](https://docs.nestjs.com/providers#dependency-injection).

Any injected provider must be visible within the module scope (loosely
speaking, the containing module) of the class it is being injected into. This
can be done by:

- defining the provider in the same module scope
- exporting the provider from one module scope and importing that module into the
  module scope of the class being injected into
- exporting the provider from a module that is marked as global using the
  `@Global()` decorator

#### Injection tokens
Can be *types* (class names), *strings* or *symbols*. This depends on how the
provider with which it is associated was defined. Providers defined with the
`@Injectable()` decorator use the class name. Custom Providers may use strings
or symbols as the injection token.

**`see`** [Providers](https://docs.nestjs.com/providers)

**`see`** [Custom Providers](https://docs.nestjs.com/fundamentals/custom-providers)

**`see`** [Injection Scopes](https://docs.nestjs.com/fundamentals/injection-scopes)

**`publicapi`**

##### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `object` |
| `key` | `string` \| `symbol` |
| `index?` | `number` |

##### Returns

`void`

#### Defined in

[packages/es-cqrs/src/decorators/inject-repository.decorator.ts:9](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/decorators/inject-repository.decorator.ts#L9)

___

### createAsyncProvider

▸ **createAsyncProvider**<`T`\>(`provider`, `token`): `Provider`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<`T`\> |
| `token` | `string` |

#### Returns

`Provider`

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:16](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/interfaces/async-provider.ts#L16)

___

### createAsyncProviders

▸ **createAsyncProviders**<`T`\>(`provider`, `token`): `Provider`[]

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | [`AsyncProvider`](../wiki/es-cqrs.AsyncProvider)<`T`\> |
| `token` | `string` |

#### Returns

`Provider`[]

#### Defined in

[packages/es-cqrs/src/interfaces/async-provider.ts:46](https://github.com/sclable/nestjs-libs/blob/1b3e662/packages/es-cqrs/src/interfaces/async-provider.ts#L46)
