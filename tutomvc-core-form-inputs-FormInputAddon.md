tutomvc\core\form\inputs\FormInputAddon
===============

Addon for {@link tutomvc\core\form\groups\FormInputGroup}.&lt;br/&gt;
Doesn&#039;t have any value, just a visual addon.




* Class name: FormInputAddon
* Namespace: tutomvc\core\form\inputs
* Parent class: [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)



Constants
----------


### REGEX_NAME

    const REGEX_NAME = "/([A-Za-z0-9-_]+)/ix"





### REGEX_SANITIZE_ID

    const REGEX_SANITIZE_ID = "/[^A-Za-z0-9-]+/"





### REGEX_SANITIZE_NAME

    const REGEX_SANITIZE_NAME = "/[^\[\]A-Za-z0-9-]+/"





### REGEX_ELEMENT_NAME

    const REGEX_ELEMENT_NAME = "/(.*?)\[([0-9]+)\](.*)/ix"





### REGEX_GROUP_NAME

    const REGEX_GROUP_NAME = "/\[([^\]]*)\]/ix"





### CSS_CLASS

    const CSS_CLASS = "tutomvc-form-element"





Properties
----------


### $_value

    protected mixed $_value





* Visibility: **protected**


### $_label

    protected mixed $_label





* Visibility: **protected**


### $_id

    protected mixed $_id





* Visibility: **protected**


### $_description

    protected mixed $_description





* Visibility: **protected**


### $_single

    protected mixed $_single = TRUE





* Visibility: **protected**


### $_index

    protected mixed $_index = NULL





* Visibility: **protected**


### $_defaultValue

    protected mixed $_defaultValue





* Visibility: **protected**


### $_parentName

    protected mixed $_parentName





* Visibility: **protected**


### $_validationMethod

    protected mixed $_validationMethod





* Visibility: **protected**


### $_errorMessage

    protected mixed $_errorMessage





* Visibility: **protected**


### $_name

    protected mixed $_name





* Visibility: **protected**


Methods
-------


### __construct

    mixed tutomvc\core\model\NameObject::__construct($name)





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)


#### Arguments
* $name **mixed**



### getFormElement

    string tutomvc\core\form\FormElement::getFormElement()

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getName

    string tutomvc\core\model\NameObject::getName()





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)




### sanitizeID

    mixed tutomvc\core\form\FormElement::sanitizeID(string $name)

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.



* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $name **string**



### sanitizeName

    mixed tutomvc\core\form\FormElement::sanitizeName(string $elementName)

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.



* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $elementName **string**



### matchElementName

    mixed tutomvc\core\form\FormElement::matchElementName(string $elementName)





* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $elementName **string**



### extractNames

    null|string tutomvc\core\form\FormElement::extractNames(string $elementName)





* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $elementName **string**



### extractAncestorName

    null|string tutomvc\core\form\FormElement::extractAncestorName(string $elementName)





* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $elementName **string**



### extractAncestorIndex

    null|string tutomvc\core\form\FormElement::extractAncestorIndex(string $elementName)





* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $elementName **string**



### extractGroupNames

    null|string tutomvc\core\form\FormElement::extractGroupNames(string $elementName)





* Visibility: **public**
* This method is **static**.
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $elementName **string**



### parse

    boolean tutomvc\core\form\FormElement::parse(array $dataArray)

Parse the data as array ($_POST) and the function will automatically parse the data to the form.

Same as setValue( $_POST[ name ] )

* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $dataArray **array**



### clearError

    mixed tutomvc\core\form\FormElement::clearError()

Removes error message for user.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### validate

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::validate()

Possibility to validate the value of the FormElement through call_user_func_array.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setLabel

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setLabel(string $title)

Label / title.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $title **string**



### getLabel

    null|string tutomvc\core\form\FormElement::getLabel()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setDescription

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setDescription($description)

A short help text about this form element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $description **mixed**



### getDescription

    null|string tutomvc\core\form\FormElement::getDescription()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getFormElementAttributes

    array tutomvc\core\form\FormElement::getFormElementAttributes()

An array that contains all the attributes and attribute-data that the element will output.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getFormElementAttributesAsString

    string tutomvc\core\form\FormElement::getFormElementAttributesAsString()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getElement

    string tutomvc\core\form\FormElement::getElement()

Generates the HTML for output. Including header-, error-, form- and footer- element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getHeaderElement

    string tutomvc\core\form\FormElement::getHeaderElement()

Generates HTML for header-element. Normally just the label-element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getFooterElement

    string tutomvc\core\form\FormElement::getFooterElement()

Generates HTML for footer-element. Normally the description in a span-element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getErrorMessageElement

    string tutomvc\core\form\FormElement::getErrorMessageElement()

Generates div containing error message.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### isSingle

    boolean tutomvc\core\form\FormElement::isSingle()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setSingle

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setSingle(boolean $single)

Whether this form element just contains a single input of data.

If not, the data/value usually is an array and the element name ends with [].

* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $single **boolean**



### getIndex

    null|integer tutomvc\core\form\FormElement::getIndex()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setIndex

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setIndex(null|integer $index)

Will be used if this single is set to false.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $index **null|integer**



### setName

    \tutomvc\core\model\NameObject tutomvc\core\model\NameObject::setName(string $name)





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)


#### Arguments
* $name **string**



### getID

    string tutomvc\core\form\FormElement::getID()

Returns a autogenerated ID that is a sanitized version of the element name.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setValue

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setValue($value)

The value.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $value **mixed**



### getValue

    mixed tutomvc\core\form\FormElement::getValue(callable|null $call_user_func)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $call_user_func **callable|null** - &lt;p&gt;Set a callable method that will filter the value before returned.&lt;/p&gt;



### getDefaultValue

    mixed tutomvc\core\form\FormElement::getDefaultValue()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setDefaultValue

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setDefaultValue(mixed $defaultValue)

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $defaultValue **mixed**



### hasParent

    boolean tutomvc\core\form\FormElement::hasParent()

Is this a nested form element?



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setParentName

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setParentName(string $parentName)

If this form element is nested, it will have a parent name.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $parentName **string**



### getParentName

    mixed tutomvc\core\form\FormElement::getParentName()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getElementName

    string tutomvc\core\form\FormElement::getElementName()

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getValidationMethod

    callable|null tutomvc\core\form\FormElement::getValidationMethod()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setValidationMethod

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setValidationMethod(callable $validationMethod)

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $validationMethod **callable**



### getErrorMessage

    mixed tutomvc\core\form\FormElement::getErrorMessage()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### hasError

    boolean tutomvc\core\form\FormElement::hasError()

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### setErrorMessage

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setErrorMessage(string $errorMessage)

Error message for the user.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $errorMessage **string**


