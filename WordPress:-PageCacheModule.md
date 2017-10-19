### Store whole pages as HTML for faster page speed

Fast page speed is key for good ranking on search engines. If you're site doesn't require to do queries on every page load - this is perfect for optimize your speed.

### Activating in the code
Activate the module from your main facade. Preferably when preparing models.
```php
use tutomvc\wp\pagecache\PageCacheModule;

$this->registerModule( new PageCacheFacade() );
```

### Activating in the WP admin panel
Visit your Settings -> Page Cache and follow the instructions.

![Page Cache settings](http://tutomvc.com/wp-content/uploads/2017/10/screencapture-tutomvc-dev-wp-admin-options-general-php-1508398241952.png)