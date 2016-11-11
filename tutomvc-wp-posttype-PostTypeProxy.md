tutomvc\wp\posttype\PostTypeProxy
===============






* Class name: PostTypeProxy
* Namespace: tutomvc\wp\posttype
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



### onRegister

    mixed tutomvc\wp\core\CoreClass::onRegister()

Called by the framework when registered and in the facade scope.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)




### get

    mixed|null tutomvc\wp\core\model\proxy\Proxy::get($key)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)


#### Arguments
* $key **mixed**



### init

    mixed tutomvc\wp\posttype\PostTypeProxy::init()





* Visibility: **public**




### admin_init

    mixed tutomvc\wp\posttype\PostTypeProxy::admin_init()





* Visibility: **public**




### current_screen

    mixed tutomvc\wp\posttype\PostTypeProxy::current_screen()





* Visibility: **public**




### post_updated

    mixed tutomvc\wp\posttype\PostTypeProxy::post_updated($postID, $postAfter, $postBefore)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $postAfter **mixed**
* $postBefore **mixed**



### pre_post_update

    mixed tutomvc\wp\posttype\PostTypeProxy::pre_post_update($postID, $data)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $data **mixed**



### wp_insert_post

    mixed tutomvc\wp\posttype\PostTypeProxy::wp_insert_post($postID, $post, $update)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $post **mixed**
* $update **mixed**



### default_title

    string tutomvc\wp\posttype\PostTypeProxy::default_title(string $post_title, \WP_Post $post)





* Visibility: **public**


#### Arguments
* $post_title **string**
* $post **WP_Post**



### wp_insert_post_data

    array tutomvc\wp\posttype\PostTypeProxy::wp_insert_post_data(array $data, array $postarr)





* Visibility: **public**


#### Arguments
* $data **array**
* $postarr **array**



### post_updated_messages

    mixed tutomvc\wp\posttype\PostTypeProxy::post_updated_messages($messages)





* Visibility: **public**


#### Arguments
* $messages **mixed**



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



