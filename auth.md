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

## Functions

### LocalAuth

▸ `Const` **LocalAuth**(): `CustomDecorator`<`string`\>

#### Returns

`CustomDecorator`<`string`\>

#### Defined in

[packages/auth/src/decorators/local-auth.decorator.ts:4](https://github.com/sclable/nestjs-libs/blob/574498f/packages/auth/src/decorators/local-auth.decorator.ts#L4)

___

### Public

▸ `Const` **Public**(): `CustomDecorator`<`string`\>

#### Returns

`CustomDecorator`<`string`\>

#### Defined in

[packages/auth/src/decorators/public.decorator.ts:4](https://github.com/sclable/nestjs-libs/blob/574498f/packages/auth/src/decorators/public.decorator.ts#L4)
