tutomvc\wp\core\model\Model
===============






* Class name: Model
* Namespace: tutomvc\wp\core\model





Properties
----------


### $_facadeKey

    protected mixed $_facadeKey





* Visibility: **protected**


### $_proxyMap

    protected mixed $_proxyMap = array()





* Visibility: **protected**


### $_instanceMap

    protected mixed $_instanceMap = array()





* Visibility: **protected**
* This property is **static**.


Methods
-------


### __construct

    mixed tutomvc\wp\core\model\Model::__construct($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### getInstance

    mixed tutomvc\wp\core\model\Model::getInstance($key)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $key **mixed**



### registerProxy

    \tutomvc\wp\core\model\proxy\Proxy tutomvc\wp\core\model\Model::registerProxy(\tutomvc\wp\core\model\proxy\Proxy $proxy)





* Visibility: **public**


#### Arguments
* $proxy **[tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)**



### getProxy

    \tutomvc\wp\core\model\proxy\Proxy|null tutomvc\wp\core\model\Model::getProxy($name)





* Visibility: **public**


#### Arguments
* $name **mixed**



### hasProxy

    mixed tutomvc\wp\core\model\Model::hasProxy($name)





* Visibility: **public**


#### Arguments
* $name **mixed**


