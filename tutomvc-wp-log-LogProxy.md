tutomvc\wp\log\LogProxy
===============






* Class name: LogProxy
* Namespace: tutomvc\wp\log
* Parent class: [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)



Constants
----------


### NAME

    const NAME = __CLASS__





### ROOT_DIR_NAME

    const ROOT_DIR_NAME = "tutomvc_logs"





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
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $name **mixed**



### add

    mixed tutomvc\wp\core\model\proxy\Proxy::add(mixed $item, null $key, boolean $override)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $item **mixed**
* $key **null**
* $override **boolean**



### delete

    boolean tutomvc\wp\core\model\proxy\Proxy::delete($key)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $key **mixed**



### createLogFile

    mixed tutomvc\wp\log\LogProxy::createLogFile($file)





* Visibility: **protected**


#### Arguments
* $file **mixed**



### getMap

    mixed tutomvc\wp\core\model\proxy\Proxy::getMap()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




### getLogFileByTimestamp

    mixed tutomvc\wp\log\LogProxy::getLogFileByTimestamp($time)





* Visibility: **public**


#### Arguments
* $time **mixed**



### getLogFilePath

    mixed tutomvc\wp\log\LogProxy::getLogFilePath($year, $month, $day)





* Visibility: **public**


#### Arguments
* $year **mixed**
* $month **mixed**
* $day **mixed**



### getLogPath

    mixed tutomvc\wp\log\LogProxy::getLogPath($relativePath)





* Visibility: **public**


#### Arguments
* $relativePath **mixed**



### onRegister

    mixed tutomvc\wp\core\CoreClass::onRegister()

Called by the framework when registered and in the facade scope.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)




### has

    mixed tutomvc\wp\core\model\proxy\Proxy::has($key)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $key **mixed**



### count

    mixed tutomvc\wp\core\model\proxy\Proxy::count()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




### get

    mixed|null tutomvc\wp\core\model\proxy\Proxy::get($key)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $key **mixed**



### getName

    mixed tutomvc\wp\core\model\proxy\Proxy::getName()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




### setCacheEnabled

    mixed tutomvc\wp\core\model\proxy\Proxy::setCacheEnabled(boolean $value, integer $cacheExpirationTimeInSeconds)

Use WP Cache to cache all items added to this proxy.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $value **boolean**
* $cacheExpirationTimeInSeconds **integer**



### isCacheEnabled

    mixed tutomvc\wp\core\model\proxy\Proxy::isCacheEnabled()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




### getCacheGroupName

    mixed tutomvc\wp\core\model\proxy\Proxy::getCacheGroupName()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




### getCacheMapKeyName

    mixed tutomvc\wp\core\model\proxy\Proxy::getCacheMapKeyName()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




### getCacheExpirationTimeInSeconds

    integer tutomvc\wp\core\model\proxy\Proxy::getCacheExpirationTimeInSeconds()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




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



