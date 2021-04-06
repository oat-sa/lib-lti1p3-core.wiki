# Table of contents

- [New features](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#new-features)
    - [PHP 8 support](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-4.x-to-5.x#php-8-support)
    - [New keys / algorithms handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#new-keys--algorithms-handling)
    - [New JWT handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#new-jwt-handling)
- [Breaking changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#breaking-changes)
    - [LTI message parameters handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#lti-message-parameters-handling)
    - [LTI message payload tokens handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#lti-message-payload-tokens-handling)
    - [Resource properties handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#resource-properties-handling)
    - [User identity additional properties handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#user-identity-additional-properties-handling)

# New features

You can find below the list of new features offered by version 5.x.

### New LTI service server abstraction layer

Version 5.x provides now a [LtiServiceServer](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/LtiServiceServer.php) component:
- implements [PSR-15 RequestHandlerInterface](https://www.php-fig.org/psr/psr-15/#21-psrhttpserverrequesthandlerinterface)
- decorates any [LtiServiceServerRequestHandlerInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/Handler/LtiServiceServerRequestHandlerInterface.php) implementation
- automates service access token and scopes validation
- automates service request method validation
- automates service request content type validation

To use it, first create your [LtiServiceServerRequestHandlerInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/Handler/LtiServiceServerRequestHandlerInterface.php) implementation:
```php
<?php

use OAT\Library\Lti1p3Core\Service\Server\Handler\LtiServiceServerRequestHandlerInterface;

$handler = new class($func, $contentType, $methods, $scopes) implements LtiServiceServerRequestHandlerInterface
{
    public function getServiceName(): string
    {
        return 'some-service';
    }

    public function getAllowedContentType(): ?string
    {
        return ...;
    }

    public function getAllowedMethods(): array
    {
        return ['...]
    }

    public function getAllowedScopes(): array
    {
        return [...];
    }

    public function handleServiceRequest(RegistrationInterface $registration, ServerRequestInterface $request): ResponseInterface
    {
        // ....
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
