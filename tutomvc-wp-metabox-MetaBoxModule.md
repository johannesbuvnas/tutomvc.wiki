tutomvc\wp\metabox\MetaBoxModule
===============






* Class name: MetaBoxModule
* Namespace: tutomvc\wp\metabox







Methods
-------


### apply_filters

    mixed|void tutomvc\wp\metabox\MetaBoxModule::apply_filters($value, \tutomvc\core\form\FormElement $formElement, integer $postID)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $value **mixed**
* $formElement **[tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)**
* $postID **integer**



### constructFilterHookName

    string tutomvc\wp\metabox\MetaBoxModule::constructFilterHookName(\tutomvc\core\form\FormElement $formElement)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $formElement **[tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)**



### add

    mixed tutomvc\wp\metabox\MetaBoxModule::add(\tutomvc\wp\metabox\MetaBox $metaBox)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $metaBox **[tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)**



### get

    \tutomvc\wp\metabox\MetaBox|null tutomvc\wp\metabox\MetaBoxModule::get($metaBoxName)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $metaBoxName **mixed**



### getWPPostMeta

    mixed tutomvc\wp\metabox\MetaBoxModule::getWPPostMeta(integer $postID, \tutomvc\wp\metabox\MetaBox $metaBox, \tutomvc\core\form\FormElement|null $formElement, integer|null $fissionIndex)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $postID **integer**
* $metaBox **[tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)**
* $formElement **[tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)|null**
* $fissionIndex **integer|null**



### getWPPostMetaByName

    boolean|mixed tutomvc\wp\metabox\MetaBoxModule::getWPPostMetaByName(integer $postID, string $metaBoxName, null|string $formElementName, null|integer $fissionIndex)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $postID **integer**
* $metaBoxName **string**
* $formElementName **null|string**
* $fissionIndex **null|integer**



### remove

    boolean tutomvc\wp\metabox\MetaBoxModule::remove($metaBoxName)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $metaBoxName **mixed**



### getInstance

    \tutomvc\wp\core\facade\Facade|\tutomvc\wp\metabox\MetaBoxModuleFacade tutomvc\wp\metabox\MetaBoxModule::getInstance()





* Visibility: **public**
* This method is **static**.




### getProxy

    null|\tutomvc\wp\metabox\MetaBoxProxy tutomvc\wp\metabox\MetaBoxModule::getProxy()





* Visibility: **public**
* This method is **static**.



