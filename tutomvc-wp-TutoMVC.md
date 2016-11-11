tutomvc\wp\TutoMVC
===============






* Class name: TutoMVC
* Namespace: tutomvc\wp



Constants
----------


### NAME

    const NAME = "tutomvc"





### ACTION_INIT

    const ACTION_INIT = "tutomvc_init"





### ACTION_FACADE_INIT

    const ACTION_FACADE_INIT = "tutomvc_facade_init"





### SCRIPT_JS

    const SCRIPT_JS = "tutomvc-core-js"





### SCRIPT_JS_PATH

    const SCRIPT_JS_PATH = "deploy/com.tutomvc.core.js"





Properties
----------


### $_initiated

    private mixed $_initiated = FALSE





* Visibility: **private**
* This property is **static**.


### $_domain

    private mixed $_domain = ""





* Visibility: **private**
* This property is **static**.


### $_wpRelativeRoot

    private mixed $_wpRelativeRoot = ""





* Visibility: **private**
* This property is **static**.


### $_documentRoot

    private mixed $_documentRoot = ""





* Visibility: **private**
* This property is **static**.


### $_root

    private mixed $_root = ""





* Visibility: **private**
* This property is **static**.


### $_url

    private mixed $_url = ""





* Visibility: **private**
* This property is **static**.


### $_facadeMap

    private mixed $_facadeMap = array()





* Visibility: **private**
* This property is **static**.


### $_pkg

    private mixed $_pkg





* Visibility: **private**
* This property is **static**.


Methods
-------


### initialize

    mixed tutomvc\wp\TutoMVC::initialize()

Initializie.



* Visibility: **public**
* This method is **static**.




### startup

    \tutomvc\wp\core\facade\Facade tutomvc\wp\TutoMVC::startup(\tutomvc\wp\core\facade\Facade $facade)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $facade **[tutomvc\wp\core\facade\Facade](tutomvc-wp-core-facade-Facade.md)**



### getRoot

    mixed tutomvc\wp\TutoMVC::getRoot($relativePath)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $relativePath **mixed**



### getDocumentRoot

    mixed tutomvc\wp\TutoMVC::getDocumentRoot($relativePath)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $relativePath **mixed**



### getWPRelativeRoot

    mixed tutomvc\wp\TutoMVC::getWPRelativeRoot($relativePath)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $relativePath **mixed**



### getURL

    mixed tutomvc\wp\TutoMVC::getURL($relativePath)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $relativePath **mixed**



### getVersion

    mixed tutomvc\wp\TutoMVC::getVersion()





* Visibility: **public**
* This method is **static**.




### getPackageAsJSON

    mixed tutomvc\wp\TutoMVC::getPackageAsJSON($param)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $param **mixed**


