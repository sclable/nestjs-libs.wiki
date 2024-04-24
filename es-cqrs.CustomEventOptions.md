# Interface: CustomEventOptions

[es-cqrs](../wiki/es-cqrs).CustomEventOptions

## Table of contents

### Properties

- [queueById](../wiki/es-cqrs.CustomEventOptions#queuebyid)
- [skipQueue](../wiki/es-cqrs.CustomEventOptions#skipqueue)
- [version](../wiki/es-cqrs.CustomEventOptions#version)

## Properties

### queueById

• `Optional` **queueById**: `string`

Custom ID to use for the event-handler queue

Useful to group together event-handlers that belong to different aggregates but depend on each other

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:7](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/interfaces/custom-event-options.ts#L7)

___

### skipQueue

• `Optional` **skipQueue**: `boolean`

Skip the event-handler from queueing

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:10](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/interfaces/custom-event-options.ts#L10)

___

### version

• `Optional` **version**: `number`

Version of the event

#### Defined in

[packages/es-cqrs/src/interfaces/custom-event-options.ts:13](https://github.com/sclable/nestjs-libs/blob/4a47f2f31e872cbad63e8fce5349a966a9a2fe00/packages/es-cqrs/src/interfaces/custom-event-options.ts#L13)
