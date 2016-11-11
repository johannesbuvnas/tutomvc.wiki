tutomvc\wp\core\view\View
===============






* Class name: View
* Namespace: tutomvc\wp\core\view





Properties
----------


### $_facadeKey

    protected mixed $_facadeKey





* Visibility: **protected**


### $_instanceMap

    protected mixed $_instanceMap = array()





* Visibility: **protected**
* This property is **static**.


Methods
-------


### __construct

    mixed tutomvc\wp\core\view\View::__construct($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### getInstance

    mixed tutomvc\wp\core\view\View::getInstance($key)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $key **mixed**



### render

    string|boolean tutomvc\wp\core\view\View::render(string $viewComponent, null|string $name, array $dataProvider, boolean $returnOutput)





* Visibility: **public**


#### Arguments
* $viewComponent **string**
* $name **null|string**
* $dataProvider **array**
* $returnOutput **boolean**



### getViewComponentRealpath

    null|string tutomvc\wp\core\view\View::getViewComponentRealpath($relativeFilePath, null|string $name)





* Visibility: **public**


#### Arguments
* $relativeFilePath **mixed**
* $name **null|string**


