## Abstracting cache
(Some servers have APC some have APCu some of them even different caching engines) all you need is:

```php
//This line goes in config
Cache::init(new \Core\Cache\Driver\APCu());
```

Currently core.php comes with APC and APCu cache drivers.
To make/use custom cache driver just implement \Core\Cache\Driver interface and use it via ```Cache::init()```.

```php
//usage
Cache::set('key','value');
Cache::get('key');
Cache::exists('key');
Cache::remove('key');
Cache::clean();

//Isolating app cache from another apps caches
Cache::setPrefix('myAppCachePrefix');