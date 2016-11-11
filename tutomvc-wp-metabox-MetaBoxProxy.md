tutomvc\wp\metabox\MetaBoxProxy
===============






* Class name: MetaBoxProxy
* Namespace: tutomvc\wp\metabox
* Parent class: [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)



Constants
----------


### NAME

    const NAME = __CLASS__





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



### getPostMetaByMetaKey

    array|mixed|null|void tutomvc\wp\metabox\MetaBoxProxy::getPostMetaByMetaKey(integer|string $postID, string $metaKey, boolean $suppressFilters)





* Visibility: **public**


#### Arguments
* $postID **integer|string**
* $metaKey **string**
* $suppressFilters **boolean**



### mapPostMeta

    null|array tutomvc\wp\metabox\MetaBoxProxy::mapPostMeta(array $valueMap, integer|string $postID, \tutomvc\core\form\groups\FormGroup $formElement, boolean $suppressFilters)





* Visibility: **public**


#### Arguments
* $valueMap **array**
* $postID **integer|string**
* $formElement **[tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)**
* $suppressFilters **boolean**



### getPostMetaFromDB

    mixed tutomvc\wp\metabox\MetaBoxProxy::getPostMetaFromDB($postID, $metaKey, $isSingle)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $metaKey **mixed**
* $isSingle **mixed**



### getPostMeta

    mixed tutomvc\wp\metabox\MetaBoxProxy::getPostMeta(integer $postID, \tutomvc\wp\metabox\MetaBox $metaBox, \tutomvc\core\form\FormElement|null $formElement, integer|null $fissionIndex)





* Visibility: **public**


#### Arguments
* $postID **integer**
* $metaBox **[tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)**
* $formElement **[tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)|null**
* $fissionIndex **integer|null**



### getPostMetaByName

    boolean|mixed tutomvc\wp\metabox\MetaBoxProxy::getPostMetaByName(integer $postID, string $metaBoxName, null|string $formElementName, null|integer $fissionIndex)





* Visibility: **public**


#### Arguments
* $postID **integer**
* $metaBoxName **string**
* $formElementName **null|string**
* $fissionIndex **null|integer**



### onRegister

    mixed tutomvc\wp\core\CoreClass::onRegister()

Called by the framework when registered and in the facade scope.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)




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



### getMap

    mixed tutomvc\wp\core\model\proxy\Proxy::getMap()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)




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



