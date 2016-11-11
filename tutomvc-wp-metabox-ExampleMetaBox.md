tutomvc\wp\metabox\ExampleMetaBox
===============

This is a **advanced** type of FormGroup that is fissionable.&lt;br/&gt;
Meaning it can be multiplicate itself.




* Class name: ExampleMetaBox
* Namespace: tutomvc\wp\metabox
* Parent class: [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)



Constants
----------


### NAME

    const NAME = "example"





### WP_EDITOR

    const WP_EDITOR = "wp_editor"





### CONTEXT_NORMAL

    const CONTEXT_NORMAL = "normal"





### CONTEXT_ADVANCED

    const CONTEXT_ADVANCED = "advanced"





### CONTEXT_SIDE

    const CONTEXT_SIDE = "side"





### PRIORITY_HIGH

    const PRIORITY_HIGH = "high"





### PRIORITY_CORE

    const PRIORITY_CORE = "core"





### PRIORITY_DEFAULT

    const PRIORITY_DEFAULT = "default"





### PRIORITY_LOW

    const PRIORITY_LOW = "low"





### BUTTON_NAME_ADD_BEFORE

    const BUTTON_NAME_ADD_BEFORE = "_tutomvc_fissile_form_group_add_before"





### BUTTON_NAME_ADD_AFTER

    const BUTTON_NAME_ADD_AFTER = "_tutomvc_fissile_form_group_add_after"





### BUTTON_NAME_DELETE

    const BUTTON_NAME_DELETE = "_tutomvc_fissile_form_group_delete"





### INPUT_INDEX_SELECTOR

    const INPUT_INDEX_SELECTOR = "_tutomvc_fissile_form_group_index_selector"





### INPUT_DELETE

    const INPUT_DELETE = "_tutomvc_fissile_form_group_delete"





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


### $_postTypes

    protected mixed $_postTypes





* Visibility: **protected**


### $_context

    protected mixed $_context





* Visibility: **protected**


### $_priority

    protected mixed $_priority





* Visibility: **protected**


### $_max

    protected mixed $_max = 1





* Visibility: **protected**


### $_min

    protected mixed $_min = 1





* Visibility: **protected**


### $_includeFallback

    protected mixed $_includeFallback = TRUE





* Visibility: **protected**


### $_isSingle

    private mixed $_isSingle = TRUE





* Visibility: **private**


### $_formElementsMap

    protected mixed $_formElementsMap = array()





* Visibility: **protected**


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



### render

    mixed tutomvc\wp\metabox\MetaBox::render($post, $metabox)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $post **mixed**
* $metabox **mixed**



### filter

    mixed tutomvc\wp\metabox\MetaBox::filter($postID, $metaKey, $metaValue)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $postID **mixed**
* $metaKey **mixed**
* $metaValue **mixed**



### countFissions

    integer tutomvc\wp\metabox\MetaBox::countFissions($postID)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $postID **mixed**



### update

    mixed tutomvc\wp\metabox\MetaBox::update($postID)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $postID **mixed**



### clear

    mixed tutomvc\wp\metabox\MetaBox::clear($postID)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $postID **mixed**



### getPostTypes

    array tutomvc\wp\metabox\MetaBox::getPostTypes()





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)




### getContext

    mixed tutomvc\wp\metabox\MetaBox::getContext()





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)




### setContext

    mixed tutomvc\wp\metabox\MetaBox::setContext(mixed $context)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $context **mixed**



### getPriority

    mixed tutomvc\wp\metabox\MetaBox::getPriority()





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)




### setPriority

    mixed tutomvc\wp\metabox\MetaBox::setPriority(mixed $priority)





* Visibility: **public**
* This method is defined by [tutomvc\wp\metabox\MetaBox](tutomvc-wp-metabox-MetaBox.md)


#### Arguments
* $priority **mixed**



### createCloneAt

    mixed tutomvc\core\form\groups\FissileFormGroup::createCloneAt($index)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $index **mixed**



### formatRootElementName

    mixed tutomvc\core\form\groups\FissileFormGroup::formatRootElementName($rootName)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $rootName **mixed**



### count

    mixed tutomvc\core\form\groups\FissileFormGroup::count()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)




### findFormElementByElementName

    null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup tutomvc\core\form\groups\FormGroup::findFormElementByElementName($elementName)

Search for the object based on the generated name-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $elementName **mixed**



### getValueMapByElementName

    array|boolean|string tutomvc\core\form\groups\FormGroup::getValueMapByElementName(string $elementName)

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $elementName **string**



### getElement

    string tutomvc\core\form\FormElement::getElement()

Generates the HTML for output. Including header-, error-, form- and footer- element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getSingleElement

    mixed tutomvc\core\form\groups\FissileFormGroup::getSingleElement($index)





* Visibility: **protected**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $index **mixed**



### getSingleElementIndexSelector

    mixed tutomvc\core\form\groups\FissileFormGroup::getSingleElementIndexSelector($index)





* Visibility: **protected**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $index **mixed**



### getHeaderElement

    string tutomvc\core\form\FormElement::getHeaderElement()

Generates HTML for header-element. Normally just the label-element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getTopNavElement

    mixed tutomvc\core\form\groups\FissileFormGroup::getTopNavElement()





* Visibility: **protected**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)




### getFooterElement

    string tutomvc\core\form\FormElement::getFooterElement()

Generates HTML for footer-element. Normally the description in a span-element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getFormElementByElementName

    null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup tutomvc\core\form\groups\FormGroup::getFormElementByElementName($elementName)

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $elementName **mixed**



### hasReachedMax

    mixed tutomvc\core\form\groups\FissileFormGroup::hasReachedMax()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)




### setSingle

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setSingle(boolean $single)

Whether this form element just contains a single input of data.

If not, the data/value usually is an array and the element name ends with [].

* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $single **boolean**



### getMax

    integer tutomvc\core\form\groups\FissileFormGroup::getMax()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)




### setMax

    \tutomvc\core\form\groups\FissileFormGroup tutomvc\core\form\groups\FissileFormGroup::setMax(integer $max)

Max amount of duplications.

A int lower than one equals to unlimited.

* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $max **integer**



### getMin

    integer tutomvc\core\form\groups\FissileFormGroup::getMin()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)




### setMin

    \tutomvc\core\form\groups\FissileFormGroup tutomvc\core\form\groups\FissileFormGroup::setMin(integer $min)

Minimum amount of duplications.

A int lower than one equals to unlimited.

* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $min **integer**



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



### getValueMapAt

    array tutomvc\core\form\groups\FormGroup::getValueMapAt(null $index)

Generates a value map with a specific index.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $index **null**



### getFlatValue

    array|null tutomvc\core\form\groups\FormGroup::getFlatValue(callable|null $call_user_func)

Generates a non-nested array with the key equals the name-attr / element name.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $call_user_func **callable|null**



### getValueAt

    mixed tutomvc\core\form\groups\FissileFormGroup::getValueAt($index)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FissileFormGroup](tutomvc-core-form-groups-FissileFormGroup.md)


#### Arguments
* $index **mixed**



### setIndex

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setIndex(null|integer $index)

Will be used if this single is set to false.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $index **null|integer**



### getNameAsParent

    string tutomvc\core\form\groups\FormGroup::getNameAsParent()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)




### getErrors

    array|null tutomvc\core\form\groups\FormGroup::getErrors()

Returns nested array of errors.

If no errors exists, it returns NULL.

* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)




### addFormElement

    \tutomvc\core\form\FormElement tutomvc\core\form\groups\FormGroup::addFormElement(\tutomvc\core\form\FormElement $formElement)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $formElement **[tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)**



### removeFormElement

    boolean tutomvc\core\form\groups\FormGroup::removeFormElement($formElementName)

Only removes the element if it's a direct child of this group.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $formElementName **mixed**



### findFormElementByName

    null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup tutomvc\core\form\groups\FormGroup::findFormElementByName($name)

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.<br/>
For more accurate search see {@link findFormElementByElementName}.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $name **mixed**



### getFormElement

    string tutomvc\core\form\FormElement::getFormElement()

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### validate

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::validate()

Possibility to validate the value of the FormElement through call_user_func_array.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### clearErrors

    mixed tutomvc\core\form\groups\FormGroup::clearErrors()

Remove errors.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)




### getFlatErrors

    array|null tutomvc\core\form\groups\FormGroup::getFlatErrors()

Returns flat array of errors.

If no errors exists, it returns NULL.

* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)




### getFormElements

    array tutomvc\core\form\groups\FormGroup::getFormElements()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)




### setFormElements

    mixed tutomvc\core\form\groups\FormGroup::setFormElements(array $map)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $map **array** - &lt;FormElement&gt; $map



### getFormElementByName

    null|\tutomvc\core\form\FormElement tutomvc\core\form\groups\FormGroup::getFormElementByName($name)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $name **mixed**



### getFormElementByElementID

    null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup tutomvc\core\form\groups\FormGroup::getFormElementByElementID($elementID)

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\groups\FormGroup](tutomvc-core-form-groups-FormGroup.md)


#### Arguments
* $elementID **mixed**



### setParentName

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setParentName(string $parentName)

If this form element is nested, it will have a parent name.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $parentName **string**



### hasError

    boolean tutomvc\core\form\FormElement::hasError()

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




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




### getErrorMessageElement

    string tutomvc\core\form\FormElement::getErrorMessageElement()

Generates div containing error message.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### isSingle

    boolean tutomvc\core\form\FormElement::isSingle()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getIndex

    null|integer tutomvc\core\form\FormElement::getIndex()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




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




### setErrorMessage

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setErrorMessage(string $errorMessage)

Error message for the user.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $errorMessage **string**



### getName

    string tutomvc\core\model\NameObject::getName()





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)



