### Store segments of your page as HTML for faster page speed

Maybe you don't need to cache the whole page - then this module is perfect.
Unlike the PageCacheModule this module only stores separate view components.

### Activating
The ViewCacheModule needs to be registered as a module in your main facade and it is dependant that you have a cache driver. You can use the default local storage cache driver.
```php
function prepModel()
{
	// Activating a cache driver
	$this->setCacheDriver( new \tutomvc\wp\core\model\cache\LocalStorageCacheDriver() );

	// Activating ViewCacheModule
	$this->registerModule( new \tutomvc\wp\viewcache\ViewCacheFacade() );
}
```

### Rendering
All the view components you render through the ViewCacheFacade will check the cache for a cached version.

```php
\tutomvc\wp\viewcache\ViewCacheModule::render( "template_parts/my-view-component" );
```

### Clearing cache
You can only clear cache programmatically.

Example: A good time to clear page cache would be when you change and save a post.
Just make sure the module has been registered before you call this method.
```php
add_action("save_post", "wp_save_post");

function wp_save_post()
{
    \tutomvc\wp\viewcache\ViewCacheModule::clearAll();
}
```