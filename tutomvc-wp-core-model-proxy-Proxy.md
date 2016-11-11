tutomvc\wp\core\model\proxy\Proxy
===============






* Class name: Proxy
* Namespace: tutomvc\wp\core\model\proxy
* Parent class: [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)





Properties
----------


### $_map

    protected mixed $_map = array()





* Visibility: **protected**


### $_name

    protected mixed $_name





* Visibility: **protected**


### $_cacheEnabled

    protected mixed $_cacheEnabled = FALSE





* Visibility: **protected**


### $_cacheExpirationTimeInSeconds

    protected mixed $_cacheExpirationTimeInSeconds





* Visibility: **protected**


### $_facadeKey

    protected mixed $_facadeKey





* Visibility: **protected**


Methods
-------


### __construct

    mixed tutomvc\wp\core\model\proxy\Proxy::__construct($name)





* Visibility: **public**


#### Arguments
* $name **mixed**



### onRegister

    mixed tutomvc\wp\core\CoreClass::onRegister()

Called by the framework when registered and in the facade scope.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)




### add

    mixed tutomvc\wp\core\model\proxy\Proxy::add(mixed $item, null $key, boolean $override)





* Visibility: **public**


#### Arguments
* $item **mixed**
* $key **null**
* $override **boolean**



### delete

    boolean tutomvc\wp\core\model\proxy\Proxy::delete($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### has

    mixed tutomvc\wp\core\model\proxy\Proxy::has($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### count

    mixed tutomvc\wp\core\model\proxy\Proxy::count()





* Visibility: **public**




### get

    mixed|null tutomvc\wp\core\model\proxy\Proxy::get($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### getMap

    mixed tutomvc\wp\core\model\proxy\Proxy::getMap()





* Visibility: **public**




### getName

    mixed tutomvc\wp\core\model\proxy\Proxy::getName()





* Visibility: **public**




### setCacheEnabled

    mixed tutomvc\wp\core\model\proxy\Proxy::setCacheEnabled(boolean $value, integer $cacheExpirationTimeInSeconds)

Use WP Cache to cache all items added to this proxy.



* Visibility: **public**


#### Arguments
* $value **boolean**
* $cacheExpirationTimeInSeconds **integer**



### isCacheEnabled

    mixed tutomvc\wp\core\model\proxy\Proxy::isCacheEnabled()





* Visibility: **public**




### getCacheGroupName

    mixed tutomvc\wp\core\model\proxy\Proxy::getCacheGroupName()





* Visibility: **public**




### getCacheMapKeyName

    mixed tutomvc\wp\core\model\proxy\Proxy::getCacheMapKeyName()





* Visibility: **public**




### getCacheExpirationTimeInSeconds

    integer tutomvc\wp\core\model\proxy\Proxy::getCacheExpirationTimeInSeconds()





* Visibility: **public**




### initializeFacadeKey

    mixed tutomvc\wp\core\CoreClass::initializeFacadeKey($key)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)


#### Arguments
* $key **mixed**



### getFacade

    \tutomvc\wp\core\facade\Facade tutomvc\wp\core\CoreClass::getFacade()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)




### getFacadeKey

    mixed tutomvc\wp\core\CoreClass::getFacadeKey()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)



