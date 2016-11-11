tutomvc\wp\system\controller\actions\AdminEnqueueScriptsAction
===============






* Class name: AdminEnqueueScriptsAction
* Namespace: tutomvc\wp\system\controller\actions
* Parent class: [tutomvc\wp\core\controller\command\ActionCommand](tutomvc-wp-core-controller-command-ActionCommand.md)





Properties
----------


### $priority

    public mixed $priority = 10





* Visibility: **public**


### $acceptedArguments

    public mixed $acceptedArguments = 1





* Visibility: **public**


### $_name

    protected mixed $_name





* Visibility: **protected**


### $_executionLimit

    protected mixed $_executionLimit = -1





* Visibility: **protected**


### $_executions

    protected mixed $_executions





* Visibility: **protected**


### $_args

    protected mixed $_args





* Visibility: **protected**


### $_facadeKey

    protected mixed $_facadeKey





* Visibility: **protected**


Methods
-------


### execute

    mixed tutomvc\wp\core\controller\command\Command::execute()

Override.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### __construct

    mixed tutomvc\wp\core\controller\command\ActionCommand::__construct($priority, $acceptedArguments)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\ActionCommand](tutomvc-wp-core-controller-command-ActionCommand.md)


#### Arguments
* $priority **mixed**
* $acceptedArguments **mixed**



### register

    mixed tutomvc\wp\core\controller\command\Command::register()

Override.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### remove

    mixed tutomvc\wp\core\controller\command\Command::remove()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### setName

    mixed tutomvc\wp\core\controller\command\Command::setName($name)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)


#### Arguments
* $name **mixed**



### getName

    mixed tutomvc\wp\core\controller\command\Command::getName()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### setExecutionLimit

    mixed tutomvc\wp\core\controller\command\Command::setExecutionLimit($limit)





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)


#### Arguments
* $limit **mixed**



### getExecutionLimit

    mixed tutomvc\wp\core\controller\command\Command::getExecutionLimit()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### getExecutionCount

    mixed tutomvc\wp\core\controller\command\Command::getExecutionCount()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### hasReachedExecutionLimit

    mixed tutomvc\wp\core\controller\command\Command::hasReachedExecutionLimit()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




### onBeforeExecution

    mixed tutomvc\wp\core\controller\command\Command::onBeforeExecution()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\controller\command\Command](tutomvc-wp-core-controller-command-Command.md)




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




### onRegister

    mixed tutomvc\wp\core\CoreClass::onRegister()

Called by the framework when registered and in the facade scope.



* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)




### getFacadeKey

    mixed tutomvc\wp\core\CoreClass::getFacadeKey()





* Visibility: **public**
* This method is defined by [tutomvc\wp\core\CoreClass](tutomvc-wp-core-CoreClass.md)



