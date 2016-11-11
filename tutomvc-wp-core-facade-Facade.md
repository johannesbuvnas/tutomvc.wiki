tutomvc\wp\core\facade\Facade
===============

Class Facade




* Class name: Facade
* Namespace: tutomvc\wp\core\facade





Properties
----------


### $_instanceMap

    protected mixed $_instanceMap = array()





* Visibility: **protected**
* This property is **static**.


### $_initialized

    protected mixed $_initialized = FALSE





* Visibility: **protected**


### $_key

    protected mixed $_key





* Visibility: **protected**


### $_modulesMap

    protected mixed $_modulesMap = array()





* Visibility: **protected**


### $_root

    protected mixed $_root





* Visibility: **protected**


### $_url

    protected mixed $_url





* Visibility: **protected**


### $_model

    protected mixed $_model





* Visibility: **protected**


### $_view

    protected mixed $_view





* Visibility: **protected**


### $_controller

    protected mixed $_controller





* Visibility: **protected**


Methods
-------


### __construct

    mixed tutomvc\wp\core\facade\Facade::__construct($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### initialize

    mixed tutomvc\wp\core\facade\Facade::initialize()





* Visibility: **protected**




### prepView

    mixed tutomvc\wp\core\facade\Facade::prepView()

Override.



* Visibility: **protected**




### prepModel

    mixed tutomvc\wp\core\facade\Facade::prepModel()

Override.



* Visibility: **protected**




### prepController

    mixed tutomvc\wp\core\facade\Facade::prepController()

Override.



* Visibility: **protected**




### registerModule

    mixed tutomvc\wp\core\facade\Facade::registerModule(\tutomvc\wp\core\facade\Facade $facade)





* Visibility: **public**


#### Arguments
* $facade **[tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)**



### getInstance

    \tutomvc\wp\core\facade\Facade tutomvc\wp\core\facade\Facade::getInstance($key)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $key **mixed**



### render

    boolean|string tutomvc\wp\core\facade\Facade::render(string $relativePath, null|string $name, array $dataProvider, boolean|FALSE $returnOutput)





* Visibility: **public**


#### Arguments
* $relativePath **string** - &lt;p&gt;File path. Relative to facade&#039;s root.&lt;/p&gt;
* $name **null|string** - &lt;p&gt;Optional name of view component. {$relativePath}-{$name}.php&lt;/p&gt;
* $dataProvider **array** - &lt;p&gt;Data to send to view component.&lt;/p&gt;
* $returnOutput **boolean|FALSE**



### isViewComponent

    mixed tutomvc\wp\core\facade\Facade::isViewComponent($relativePath, $name)





* Visibility: **public**


#### Arguments
* $relativePath **mixed**
* $name **mixed**



### registerCommand

    mixed tutomvc\wp\core\facade\Facade::registerCommand(string $commandName, \tutomvc\wp\core\controller\command\Command $command)





* Visibility: **public**


#### Arguments
* $commandName **string**
* $command **[tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)** - &lt;p&gt;TODO: Move name to this function.&lt;/p&gt;



### getCommand

    NULL|\tutomvc\wp\core\controller\command\Command tutomvc\wp\core\facade\Facade::getCommand($commandName)





* Visibility: **public**


#### Arguments
* $commandName **mixed**



### removeCommand

    mixed tutomvc\wp\core\facade\Facade::removeCommand(string $commandName)





* Visibility: **public**


#### Arguments
* $commandName **string**



### hasCommand

    boolean tutomvc\wp\core\facade\Facade::hasCommand(string $commandName)





* Visibility: **public**


#### Arguments
* $commandName **string**



### registerProxy

    mixed tutomvc\wp\core\facade\Facade::registerProxy(\tutomvc\wp\core\model\proxy\Proxy $proxy)





* Visibility: **public**


#### Arguments
* $proxy **[tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)**



### hasProxy

    boolean tutomvc\wp\core\facade\Facade::hasProxy($proxyName)





* Visibility: **public**


#### Arguments
* $proxyName **mixed**



### getProxy

    null|\tutomvc\wp\core\model\proxy\Proxy tutomvc\wp\core\facade\Facade::getProxy($proxyName)





* Visibility: **public**


#### Arguments
* $proxyName **mixed**



### getKey

    mixed tutomvc\wp\core\facade\Facade::getKey()

Get key.



* Visibility: **public**




### setURL

    mixed tutomvc\wp\core\facade\Facade::setURL(string $url)





* Visibility: **public**


#### Arguments
* $url **string**



### getURL

    mixed tutomvc\wp\core\facade\Facade::getURL($relativePath)





* Visibility: **public**


#### Arguments
* $relativePath **mixed**



### setRoot

    mixed tutomvc\wp\core\facade\Facade::setRoot(string $root)





* Visibility: **public**


#### Arguments
* $root **string**



### getRoot

    mixed tutomvc\wp\core\facade\Facade::getRoot($relativePath)





* Visibility: **public**


#### Arguments
* $relativePath **mixed**



### onRegister

    mixed tutomvc\wp\core\facade\Facade::onRegister()

Called when the facade is registered within Tuto Framework and ready.



* Visibility: **public**




### getModel

    \tutomvc\wp\core\model\Model tutomvc\wp\core\facade\Facade::getModel()





* Visibility: **protected**




### getController

    \tutomvc\wp\core\controller\Controller tutomvc\wp\core\facade\Facade::getController()





* Visibility: **protected**




### getView

    \tutomvc\wp\core\view\View tutomvc\wp\core\facade\Facade::getView()





* Visibility: **protected**



