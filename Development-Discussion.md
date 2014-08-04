## Object Caching / Events

 * When an object is destroyed and removed from the cache, all registered event listeners die too.
 * `ObjectRedis` could fire an `object_cached` / `object_loaded` event. This could be a good place to register event listeners (again).
