tutomvc\wp\exception\ExceptionModuleFacade
===============

Class Facade




* Class name: ExceptionModuleFacade
* Namespace: tutomvc\wp\exception
* Parent class: [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)



Constants
----------


### KEY

    const KEY = "com.tutomvc.wp.modules.exception"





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
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $key **mixed**



### prepController

    mixed tutomvc\wp\core\facade\Facade::prepController()

Override.



* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### executeShutdown

    mixed tutomvc\wp\exception\ExceptionModuleFacade::executeShutdown()





* Visibility: **public**




### executeException

    mixed tutomvc\wp\exception\ExceptionModuleFacade::executeException($exception)





* Visibility: **public**


#### Arguments
* $exception **mixed**



### executeError

    mixed tutomvc\wp\exception\ExceptionModuleFacade::executeError($errorLevel, $errorMessage, $errorFile, $errorLine, $errorContext)





* Visibility: **public**


#### Arguments
* $errorLevel **mixed**
* $errorMessage **mixed**
* $errorFile **mixed**
* $errorLine **mixed**
* $errorContext **mixed**



### renderException

    mixed tutomvc\wp\exception\ExceptionModuleFacade::renderException(\Exception $exception)





* Visibility: **public**


#### Arguments
* $exception **Exception**



### initialize

    mixed tutomvc\wp\core\facade\Facade::initialize()





* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### prepView

    mixed tutomvc\wp\core\facade\Facade::prepView()

Override.



* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### prepModel

    mixed tutomvc\wp\core\facade\Facade::prepModel()

Override.



* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### registerModule

    mixed tutomvc\wp\core\facade\Facade::registerModule(\tutomvc\wp\core\facade\Facade $facade)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $facade **[tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)**



### getInstance

    \tutomvc\wp\core\facade\Facade tutomvc\wp\core\facade\Facade::getInstance($key)





* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $key **mixed**



### render

    boolean|string tutomvc\wp\core\facade\Facade::render(string $relativePath, null|string $name, array $dataProvider, boolean|FALSE $returnOutput)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $relativePath **string** - &lt;p&gt;File path. Relative to facade&#039;s root.&lt;/p&gt;
* $name **null|string** - &lt;p&gt;Optional name of view component. {$relativePath}-{$name}.php&lt;/p&gt;
* $dataProvider **array** - &lt;p&gt;Data to send to view component.&lt;/p&gt;
* $returnOutput **boolean|FALSE**



### isViewComponent

    mixed tutomvc\wp\core\facade\Facade::isViewComponent($relativePath, $name)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $relativePath **mixed**
* $name **mixed**



### registerCommand

    mixed tutomvc\wp\core\facade\Facade::registerCommand(string $commandName, \tutomvc\wp\core\controller\command\Command $command)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $commandName **string**
* $command **[tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)** - &lt;p&gt;TODO: Move name to this function.&lt;/p&gt;



### getCommand

    NULL|\tutomvc\wp\core\controller\command\Command tutomvc\wp\core\facade\Facade::getCommand($commandName)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $commandName **mixed**



### removeCommand

    mixed tutomvc\wp\core\facade\Facade::removeCommand(string $commandName)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $commandName **string**



### hasCommand

    boolean tutomvc\wp\core\facade\Facade::hasCommand(string $commandName)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $commandName **string**



### registerProxy

    mixed tutomvc\wp\core\facade\Facade::registerProxy(\tutomvc\wp\core\model\proxy\Proxy $proxy)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $proxy **[tutomvc\wp\core\model\proxy\Proxy](tutomvc-wp-core-model-proxy-Proxy.md)**



### hasProxy

    boolean tutomvc\wp\core\facade\Facade::hasProxy($proxyName)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $proxyName **mixed**



### getProxy

    null|\tutomvc\wp\core\model\proxy\Proxy tutomvc\wp\core\facade\Facade::getProxy($proxyName)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $proxyName **mixed**



### getKey

    mixed tutomvc\wp\core\facade\Facade::getKey()

Get key.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### setURL

    mixed tutomvc\wp\core\facade\Facade::setURL(string $url)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $url **string**



### getURL

    mixed tutomvc\wp\core\facade\Facade::getURL($relativePath)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $relativePath **mixed**



### setRoot

    mixed tutomvc\wp\core\facade\Facade::setRoot(string $root)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $root **string**



### getRoot

    mixed tutomvc\wp\core\facade\Facade::getRoot($relativePath)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)


#### Arguments
* $relativePath **mixed**



### onRegister

    mixed tutomvc\wp\core\facade\Facade::onRegister()

Called when the facade is registered within Tuto Framework and ready.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### getModel

    \tutomvc\wp\core\model\Model tutomvc\wp\core\facade\Facade::getModel()





* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### getController

    \tutomvc\wp\core\controller\Controller tutomvc\wp\core\facade\Facade::getController()





* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)




### getView

    \tutomvc\wp\core\view\View tutomvc\wp\core\facade\Facade::getView()





* Visibility: **protected**
* This method is defined by [tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)



