### Table of contents

- [Version 4.x overview](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#version-4x-overview)
- [Breaking changes](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#breaking-changes)
    - [Security keys handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#security-keys-handling)
    - [JWT handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#jwt-handling)
    - [LTI messages and payloads handling](https://github.com/oat-sa/lib-lti1p3-core/wiki/Migration-from-3.x-to-4.x#lti-messages-and-payloads-handling)

### Version 4.x overview

Version 4.x has been created to provide support form PHP 7.2 to PHP 8, and also to refresh the underlying 3rd party libraries versions.

To ensure lower risks of breaking changes in the future, new abstractions layers has been added around some of them.

Globally, top level classes of the library and their usage did not change, ensuring the migration to the version 4.x to be straightforward.

But version 4.x introduce some breaking changes on lower layers, used internally in the library, as decribed below.

### Breaking changes

#### Security keys handling

Version 4.x introduced the [KeyInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/Key/KeyInterface.php) and [KeyChainFactoryInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Security/Key/KeyChainFactoryInterface.php), and allows keys with `RS256/384/512, HS256/384/512, ES256/384/512` security algorithms.

Therefore providing security keys to the library changed from:
```php
<?php

use OAT\Library\Lti1p3Core\Security\Key\KeyChain;

$keyChain = new KeyChain(
    '1',                                // [required] identifier (used for JWT kid header)
    'mySetName',                        // [required] key set name (for grouping)
    'file://home/user/.ssh/id_rsa.pub', // [required] public key (file or content)
    'file://home/user/.ssh/id_rsa',     // [optional] private key (file or content)
    'test'                              // [optional] private key passphrase (if existing)
);
```

to:
```php
<?php

use OAT\Library\Lti1p3Core\Security\Key\KeyChainFactory;
use OAT\Library\Lti1p3Core\Security\Key\KeyInterface;

$keyChain = (new KeyChainFactory)->create(
    '1',                                // [required] identifier (used for JWT kid header)
    'mySetName',                        // [required] key set name (for grouping)
    'file://home/user/.ssh/id_rsa.pub', // [required] public key (file or content)
     KeyInterface::DEFAULT_ALGORITHM,   // [optional] public key algorithm (default: RS256)
    'file://home/user/.ssh/id_rsa',     // [optional] private key (file or content)
    'test',                             // [optional] private key passphrase (if existing)
     KeyInterface::DEFAULT_ALGORITHM    // [optional] private key algorithm (default: RS256)
);
```

#### JWT handling

Before version 4.x, the library relied directly on [lcobucci/jwt](https://github.com/lcobucci/jwt) 3rd party library for JWT handling.

Now, version 4.x provides now an abstration layer to work with JWT (to avoid breaking changes risks on 3rd party library update), built on those new interfaces:

- [TokenInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/feature/php8/src/Security/Jwt/TokenInterface.php): token representation
- [ParserInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/feature/php8/src/Security/Jwt/Parser/ParserInterface.php): for parsing tokens
- [BuilderInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/feature/php8/src/Security/Jwt/Builder/BuilderInterface.php): for building tokens
- [ValidatorInterface](https://github.com/oat-sa/lib-lti1p3-core/blob/feature/php8/src/Security/Jwt/Validator/ValidatorInterface.php): for validating tokens

You can find an usage example of those components in the [library JWT flow integration test](https://github.com/oat-sa/lib-lti1p3-core/blob/master/tests/Integration/Flow/Security/Jwt/JwtIntegrationFlowTest.php).

In version 4.x, top level compoments (launch builders, validators, etc) will rely on those interfaces, and use by default implementations already provided by the library.

#### LTI messages and payloads handling

Version 4.x introduced the usage of [collections](https://github.com/oat-sa/lib-lti1p3-core/blob/master/src/Util/Collection/CollectionInterface.php), and applied those to LTI messages and payloads.

Therefore manipulating messages changed from:
```php
<?php

use OAT\Library\Lti1p3Core\Message\LtiMessageInterface;

/** @var LtiMessageInterface $message */
$message->getParameters();                       // returns array
$message->hasParameter('something');             // returns bool
$message->getParameter('something', 'default');  // returns parameter value or 'default'
$message->getMandatoryParameter('something');    // throws exception when not found
```

to:
```php
<?php

use OAT\Library\Lti1p3Core\Message\LtiMessageInterface;

/** @var LtiMessageInterface $message */
$message->getParameters();                               // returns CollectionInterface (iterable)
$message->getParameters()->has('something');             // returns bool
$message->getParameters()->get('something', 'default');  // returns parameter value or 'default'
$message->getParameters()->getMandatory('something');    // throws exception when not found
```

And manipulating paylaods changed from:
```php
<?php

use OAT\Library\Lti1p3Core\Message\LtiMessageInterface;

/** @var LtiMessageInterface $message */
$message->getParameters();                       // returns array
$message->hasParameter('something');             // returns bool
$message->getParameter('something', 'default');  // returns parameter value or 'default'
$message->getMandatoryParameter('something');    // throws exception when not found
```

to:
```php
<?php

use OAT\Library\Lti1p3Core\Message\LtiMessageInterface;

/** @var LtiMessageInterface $message */
$message->getParameters();                               // returns CollectionInterface (iterable)
$message->getParameters()->has('something');             // returns bool
$message->getParameters()->get('something', 'default');  // returns parameter value or 'default'
$message->getParameters()->getMandatory('something');    // throws exception when not found
```