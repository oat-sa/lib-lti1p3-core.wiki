# Table of contents

- [New features](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-5.x-to-6.x#new-features)
    - [New interfaces](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-5.x-to-6.x#new-interfaces)
- [Breaking changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-5.x-to-6.x#breaking-changes)
    - [Methods signatures changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-5.x-to-6.x#methods-signatures-changes)
    - [Classes namespaces changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-5.x-to-6.x#classes-namespaces-changes)

# New features

You can find below the list of new features offered by version 6.x.

### New interfaces

Version 6.x provides new interfaces to implement if you need to customize the way core library works:

- [PlatformLaunchValidatorInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Message/Launch/Validator/Platform/PlatformLaunchValidatorInterface.php): to customize platform messages launch validation
- [ToolLaunchValidatorInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Message/Launch/Validator/Tool/ToolLaunchValidatorInterface.php): to customize tool messages launch validation
- [AccessTokenResponseGeneratorInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/OAuth2/Generator/AccessTokenResponseGeneratorInterface.php): to customize services access token generation
- [RequestAccessTokenValidatorInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/OAuth2/Validator/RequestAccessTokenValidatorInterface.php): to customize services access token validation

# Breaking changes

**Globally, top level classes of the library and their usage did not change, ensuring the migration to the version 6.x to be straightforward.**

But version 6.x introduce some methods signatures changes, as well as classes namespaces fixes, listed below.

### Methods signatures changes

- The [LtiServiceServerRequestHandlerInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Service/Server/Handler/LtiServiceServerRequestHandlerInterface.php) method `handleServiceRequest()` has been replaced with `handleValidatedServiceRequest()` that now allows to work with the launch validation result (gives access to registration, token, and scopes):
```php

use OAT\Library\Lti1p3Core\Security\OAuth2\Validator\Result\RequestAccessTokenValidationResultInterface;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

interface LtiServiceServerRequestHandlerInterface
{
    ...

    public function handleValidatedServiceRequest(
        RequestAccessTokenValidationResultInterface $validationResult,
        ServerRequestInterface $request,
        array $options = []
    ): ResponseInterface;
}
```

- The [PlatformLaunchValidator](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Message/Launch/Validator/Platform/PlatformLaunchValidator.php) now returns a [LaunchValidationResultInterface](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Message/Launch/Validator/Result/LaunchValidationResultInterface.php) instance

- The [ToolLaunchValidator](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Message/Launch/Validator/Tool/ToolLaunchValidator.php) now returns a [LaunchValidationResultInterface](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Message/Launch/Validator/Result/LaunchValidationResultInterface.php) instance

- The [RequestAccessTokenValidator](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Security/OAuth2/Validator/RequestAccessTokenValidator.php) now returns a [RequestAccessTokenValidationResultInterface](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Security/OAuth2/Validator/Result/RequestAccessTokenValidationResultInterface.php) instance

### Classes namespaces changes

- moved PlatformLaunchValidator in [Platform sub namespace](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Message/Launch/Validator/Platform)
- moved ToolLaunchValidator in [Tool sub namespace](https://github.com/oat-sa/lib-lti1p3-core/tree/master/src/Message/Launch/Validator/Tool)