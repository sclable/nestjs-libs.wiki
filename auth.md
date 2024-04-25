# Module: auth

## Table of contents

### Classes

- [ExternalAuthService](../wiki/auth.ExternalAuthService)
- [JwtGuard](../wiki/auth.JwtGuard)
- [KeycloakAuthModule](../wiki/auth.KeycloakAuthModule)
- [KeycloakGuard](../wiki/auth.KeycloakGuard)
- [LocalAuthModule](../wiki/auth.LocalAuthModule)
- [LocalAuthService](../wiki/auth.LocalAuthService)
- [LocalGuard](../wiki/auth.LocalGuard)
- [MockGuard](../wiki/auth.MockGuard)
- [UserService](../wiki/auth.UserService)

### Interfaces

- [ApplicationUser](../wiki/auth.ApplicationUser)
- [ApplicationUserContract](../wiki/auth.ApplicationUserContract)
- [AuthConfig](../wiki/auth.AuthConfig)
- [AuthProviderUserContract](../wiki/auth.AuthProviderUserContract)
- [ResourceAccess](../wiki/auth.ResourceAccess)
- [TestUserServiceContract](../wiki/auth.TestUserServiceContract)
- [UserServiceContract](../wiki/auth.UserServiceContract)

### Functions

- [LocalAuth](../wiki/auth#localauth)
- [Public](../wiki/auth#public)
- [RequestUser](../wiki/auth#requestuser)

## Functions

### LocalAuth

▸ **LocalAuth**(): `CustomDecorator`\<`string`\>

#### Returns

`CustomDecorator`\<`string`\>

#### Defined in

[packages/auth/src/decorators/local-auth.decorator.ts:4](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/decorators/local-auth.decorator.ts#L4)

___

### Public

▸ **Public**(): `CustomDecorator`\<`string`\>

#### Returns

`CustomDecorator`\<`string`\>

#### Defined in

[packages/auth/src/decorators/public.decorator.ts:4](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/decorators/public.decorator.ts#L4)

___

### RequestUser

▸ **RequestUser**(`...dataOrPipes`): `ParameterDecorator`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...dataOrPipes` | `any`[] |

#### Returns

`ParameterDecorator`

#### Defined in

[packages/auth/src/decorators/user.decorator.ts:3](https://github.com/sclable/nestjs-libs/blob/375fbf04d4d1f6fc139dd2ffaaa10a50fa760678/packages/auth/src/decorators/user.decorator.ts#L3)
