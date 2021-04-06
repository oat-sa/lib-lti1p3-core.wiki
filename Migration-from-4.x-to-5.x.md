# Table of contents

- [New features](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#new-features)
    - [New LTI service server abstraction layer](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#new-lti-service-server-abstraction-layer)
    - [Psalm support](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#psalm-support)
- [Breaking changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#breaking-changes)
    - [Methods signatures changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#methods-signatures-changes)
    - [Classes namespaces changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#classes-namespaces-changes)
    - [Classes names changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#classes-names-changes)

# New features

You can find below the list of new features offered by version 5.x.

### New LTI service server abstraction layer

Version 5.x provides now a [LtiServiceServer](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/LtiServiceServer.php) component:
- implements [PSR-15 RequestHandlerInterface](https://www.php-fig.org/psr/psr-15/#21-psrhttpserverrequesthandlerinterface)
- decorates any [LtiServiceServerRequestHandlerInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/Handler/LtiServiceServerRequestHandlerInterface.php) implementation
    - automates service access token and scopes validation
    - automates service request method validation
    - automates service request content type validation
    - automates service logs

To use it, first create your [LtiServiceServerRequestHandlerInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/Handler/LtiServiceServerRequestHandlerInterface.php) implementation:
```php
<?php

use OAT\Library\Lti1p3Core\Registration\RegistrationInterface;
use OAT\Library\Lti1p3Core\Service\Server\Handler\LtiServiceServerRequestHandlerInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Message\ResponseInterface;

$handler = new class() implements LtiServiceServerRequestHandlerInterface
{
    public function getServiceName(): string
    {
        return 'some-service';
    }

    public function getAllowedContentType(): ?string
    {
        return 'some-content-type';
    }

    public function getAllowedMethods(): array
    {
        return ['GET']
    }

    public function getAllowedScopes(): array
    {
        return ['some-scope'];
    }

    public function handleServiceRequest(
        RegistrationInterface $registration,
        ServerRequestInterface $request
    ): ResponseInterface {
        // handler logic
    }
};
``` 

To then expose it in your service endpoint using the [LtiServiceServer](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/LtiServiceServer.php):
```php
<?php

use OAT\Library\Lti1p3Core\Registration\RegistrationRepositoryInterface;
use OAT\Library\Lti1p3Core\Security\OAuth2\Validator\RequestAccessTokenValidator;
use OAT\Library\Lti1p3Core\Service\Server\LtiServiceServer;
use Psr\Http\Message\ServerRequestInterface;

/** @var ServerRequestInterface $request */
$request = ...

/** @var RegistrationRepositoryInterface $repository */
$repository = ...

$validator = new RequestAccessTokenValidator($repository);

$handler = ...

$server = new LtiServiceServer($validator, $handler);

// Generates an authenticated service response
$response = $server->handle($request);
```

**Note**: this abstraction layer is used in core based libraries (NRPS, basic outcome, etc), you can find there usage examples if needed.

### Psalm support

Version 5.x provides now [Psalm support](https://shepherd.dev/github/oat-sa/lib-lti1p3-core).

# Breaking changes

**Globally, top level classes of the library and their usage did not change, ensuring the migration to the version 5.x to be straightforward.**

But version 5.x introduce some methods signatures changes, as well as classes names and namespaces fixes, listed below.

### Methods signatures changes

If you override core components, overall nullable contructor / methods parameters have been fixed with `?` usage.

For example: `__construct(?string $parameter = null){}`.

Also, the [UserAuthenticatorInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/User/UserAuthenticatorInterface.php) now allows to work with the launch registration:
```php

use OAT\Library\Lti1p3Core\Registration\RegistrationInterface;
use OAT\Library\Lti1p3Core\Security\User\Result\UserAuthenticationResultInterface;

interface UserAuthenticatorInterface
{
    public function authenticate(
        RegistrationInterface $registration,
        string $loginHint
    ): UserAuthenticationResultInterface;
}
```

**Note**: the [OidcAuthenticator](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/Oidc/OidcAuthenticator.php) has been updated to provide the registration to your `UserAuthenticatorInterface` implementation.

### Classes namespaces changes

- moved Service\Server namespace content into [Security\OAuth2](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Security/OAuth2)
- moved UserAuthenticationResultInterface in [Result sub namespace](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Security/User/Result)
- moved UserAuthenticationResult in [Result sub namespace](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Security/User/Result)

### Classes names changes

- renamed JwksServer into [JwksRequestHandler](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/Jwks/Server/JwksRequestHandler.php)
- renamed OidcInitiationServer into [OidcInitiationRequestHandler](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/Oidc/Server/OidcInitiationRequestHandler.php)
- renamed OidcAuthenticationServer into [OidcAuthenticationRequestHandler](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/Oidc/Server/OidcAuthenticationRequestHandler.php)
- renamed AccessTokenRequestValidator into [RequestAccessTokenValidator](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/OAuth2/Validator/RequestAccessTokenValidator.php)
- renamed AccessTokenRequestValidatorResult into [RequestAccessTokenValidatorResult](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/OAuth2/Validator/Result/RequestAccessTokenValidationResult.php)
- renamed ServiceClientInterface into [LtiServiceClientInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Client/LtiServiceClientInterface.php)
- renamed ServiceClient into [LtiServiceClient](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Client/LtiServiceClient.php)