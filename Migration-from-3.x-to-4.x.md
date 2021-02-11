### Why version 4.x ?

This version has been created to provide support form PHP 7.2 to PHP 8, and also to refresh the underlying used vendor libraries versions.

Also, to ensure lower risks of breaking changes in the future due to 3rd party libraries updates, new abstractions layers has been added around some of them.

Globally, top level classes of the library did not change a lot, ensuring the migration to the 4.x versions to be not too complex.

But versions 4.x introduce some breaking changes on lower layers, used internally in the library.

### Breaking changes

#### LTI messages handling

- introduced the concept of collections