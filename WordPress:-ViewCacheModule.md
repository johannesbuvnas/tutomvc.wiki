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
