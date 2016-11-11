tutomvc\wp\core\controller\Controller
===============






* Class name: Controller
* Namespace: tutomvc\wp\core\controller





Properties
----------


### $_facadeKey

    protected mixed $_facadeKey





* Visibility: **protected**


### $_commandMap

    protected mixed $_commandMap = array()





* Visibility: **protected**


### $_instanceMap

    protected mixed $_instanceMap = array()





* Visibility: **protected**
* This property is **static**.


Methods
-------


### __construct

    mixed tutomvc\wp\core\controller\Controller::__construct($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### getInstance

    mixed tutomvc\wp\core\controller\Controller::getInstance($key)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $key **mixed**



### registerCommand

    mixed tutomvc\wp\core\controller\Controller::registerCommand(string $commandName, \tutomvc\wp\core\controller\command\Command $command)





* Visibility: **public**


#### Arguments
* $commandName **string**
* $command **[tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)**



### removeCommand

    boolean tutomvc\wp\core\controller\Controller::removeCommand(string $commandName)





* Visibility: **public**


#### Arguments
* $commandName **string**



### getCommand

    \tutomvc\wp\core\controller\command\Command|NULL tutomvc\wp\core\controller\Controller::getCommand(string $commandName)





* Visibility: **public**


#### Arguments
* $commandName **string**



### hasCommand

    boolean tutomvc\wp\core\controller\Controller::hasCommand(string $commandName)





* Visibility: **public**


#### Arguments
* $commandName **string**


