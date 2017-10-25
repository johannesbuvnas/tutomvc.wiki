## FissileFormGroup

FissileFormGroup is a FormGroup that can clone itself - like a fission - but without factoring more instances of the same class.

FissileFormGroup just clones the value map.

    * [__construct](#__construct-145)
    * [addFormElement](#addformelement-19)
    * [removeFormElement](#removeformelement-19)
    * [findFormElementByName](#findformelementbyname-19)
    * [findFormElementByElementName](#findformelementbyelementname-19)
    * [formatRootElementName](#formatrootelementname-19)
    * [formatHeaderOutput](#formatheaderoutput-40)
    * [formatFooterOutput](#formatfooteroutput-40)
    * [formatFormElementOutput](#formatformelementoutput-40)
    * [validate](#validate-40)
    * [reset](#reset-40)
    * [clearErrors](#clearerrors-19)
    * [getErrors](#geterrors-19)
    * [getFlatErrors](#getflaterrors-19)
    * [getFormElements](#getformelements-19)
    * [setFormElements](#setformelements-19)
    * [getFormElementByName](#getformelementbyname-19)
    * [getValueMapByElementName](#getvaluemapbyelementname-19)
    * [getFormElementByElementName](#getformelementbyelementname-19)
    * [getFormElementByElementID](#getformelementbyelementid-19)
    * [setValue](#setvalue-44)
    * [getValue](#getvalue-44)
    * [getFlatValue](#getflatvalue-19)
    * [getValueMapAt](#getvaluemapat-19)
    * [getNameAsParent](#getnameasparent-19)
    * [setParentName](#setparentname-40)
    * [setIndex](#setindex-40)
    * [hasError](#haserror-40)
    * [sanitizeID](#sanitizeid-40)
    * [sanitizeName](#sanitizename-40)
    * [matchElementName](#matchelementname-40)
    * [extractNames](#extractnames-40)
    * [extractAncestorName](#extractancestorname-40)
    * [extractAncestorIndex](#extractancestorindex-40)
    * [extractGroupNames](#extractgroupnames-40)
    * [parse](#parse-40)
    * [clearError](#clearerror-40)
    * [setLabel](#setlabel-40)
    * [getLabel](#getlabel-40)
    * [setDescription](#setdescription-40)
    * [getDescription](#getdescription-40)
    * [getFormElementAttributes](#getformelementattributes-40)
    * [getFormElementAttributesAsString](#getformelementattributesasstring-40)
    * [output](#output-40)
    * [formatOutput](#formatoutput-40)
    * [formatErrorMessageOutput](#formaterrormessageoutput-40)
    * [isSingle](#issingle-40)
    * [setSingle](#setsingle-40)
    * [getIndex](#getindex-40)
    * [setName](#setname-91)
    * [getID](#getid-40)
    * [getDefaultValue](#getdefaultvalue-40)
    * [setDefaultValue](#setdefaultvalue-40)
    * [hasParent](#hasparent-40)
    * [getParentName](#getparentname-40)
    * [getElementName](#getelementname-40)
    * [getValidationMethod](#getvalidationmethod-40)
    * [setValidationMethod](#setvalidationmethod-40)
    * [getErrorMessage](#geterrormessage-40)
    * [setErrorMessage](#seterrormessage-40)
    * [getName](#getname-118)
    * [resetFissions](#resetfissions-11)
    * [count](#count-36)
    * [switchToFission](#switchtofission-11)
    * [hasReachedMax](#hasreachedmax-11)
    * [getMaximumFissions](#getmaximumfissions-11)
    * [setMaximumFissions](#setmaximumfissions-11)
    * [getMinimumFissions](#getminimumfissions-11)
    * [setMinimumFissions](#setminimumfissions-11)
    * [setCurrentValueToFission](#setcurrentvaluetofission-11)
    * [setValueByFission](#setvaluebyfission-11)
    * [setFissionsValue](#setfissionsvalue-11)
    * [getFissionsValue](#getfissionsvalue-11)
    * [getFissionsValueFlatten](#getfissionsvalueflatten-11)
    * [getFissionValueAt](#getfissionvalueat-11)

* Full name: \tutomvc\core\form\groups\FissileFormGroup
* Parent class: \tutomvc\core\form\groups\FormGroup


### __construct



```php
::__construct( string $name, null $title = NULL, null $description = NULL, integer $minimumFissions = 1, integer $maximumFissions = 1 )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** | A single name-identifier. Whatever string you like. |
| `$title` | **null** |  |
| `$description` | **null** |  |
| `$minimumFissions` | **integer** | Minimum clones. A int lower than one equals to unlimited. |
| `$maximumFissions` | **integer** | Maximum clones. A int lower than one equals to unlimited. |




---

### addFormElement



```php
::addFormElement( \tutomvc\core\form\FormElement $formElement ): \tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElement` | **\tutomvc\core\form\FormElement** |  |




---

### removeFormElement

Only removes the element if it's a direct child of this group.

```php
::removeFormElement(  $formElementName ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$formElementName` | **** |  |




---

### findFormElementByName

Try to find a element by a certain name, first in this current group, and then in children. Returns the first match.

```php
::findFormElementByName(  $name ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |



**See Also:**

* \tutomvc\core\form\groups\FormGroup::findFormElementByElementName() - For more accurate search.

---

### findFormElementByElementName

Search for the object based on the generated name-attr.

```php
::findFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### formatRootElementName



```php
::formatRootElementName(  $rootName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$rootName` | **** |  |




---

### formatHeaderOutput

Generates HTML for header-element. Normally just the label-element.

```php
::formatHeaderOutput(  ): string
```







---

### formatFooterOutput

Generates HTML for footer-element. Normally the description in a span-element.

```php
::formatFooterOutput(  ): string
```







---

### formatFormElementOutput

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.

```php
::formatFormElementOutput(  ): string
```







---

### validate

Possibility to validate the value of the FormElement through call_user_func_array.

```php
::validate(  ): string|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### reset

Resets value and clear errors.

```php
::reset(  )
```







---

### clearErrors

Remove errors.

```php
::clearErrors(  )
```







---

### getErrors

Returns array of errors if errors exists.

```php
::getErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFlatErrors

Returns flat array of errors.

```php
::getFlatErrors(  ): array|null
```

If no errors exists, it returns NULL.





---

### getFormElements



```php
::getFormElements(  ): array
```







---

### setFormElements



```php
::setFormElements(  $map )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$map` | **** |  |




---

### getFormElementByName



```php
::getFormElementByName(  $name ): null|\tutomvc\core\form\FormElement
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **** |  |




---

### getValueMapByElementName

Try to find a child by it's element name.<br/>
If the child is a FormGroup: it will return a nested array with key equals the given name, and the value equals the autogenerated name-attr / element name.<br/>
If the child is not a FormGroup: it will return the element name.<br/>
If the child is not found: it will return FALSE.

```php
::getValueMapByElementName( string $elementName ): array|boolean|string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### getFormElementByElementName

Search for a child by it's autogenerated name-attr / element name.<br/>
Searches through child FormGroups as well.

```php
::getFormElementByElementName(  $elementName ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **** |  |




---

### getFormElementByElementID

Search for a child by it's id-attr.<br/>
Searches through child FormGroups as well.

```php
::getFormElementByElementID(  $elementID ): null|\tutomvc\core\form\FormElement|\tutomvc\core\form\groups\FormGroup
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementID` | **** |  |




---

### setValue

The value.

```php
::setValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getValue



```php
::getValue( callable|null $call_user_func = NULL ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** | Set a callable method that will filter the value before returned. |




---

### getFlatValue

Generates a non-nested array with the key equals the name-attr / element name.

```php
::getFlatValue( callable|null $call_user_func = NULL ): array|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getValueMapAt

Generates a value map with a specific index.

```php
::getValueMapAt( null $index = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null** |  |




---

### getNameAsParent



```php
::getNameAsParent(  ): string
```







---

### setParentName

If this form element is nested, it will have a parent name.

```php
::setParentName( string $parentName )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$parentName` | **string** |  |




---

### setIndex

Will be used if this single is set to false.

```php
::setIndex( null|integer $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **null&#124;integer** |  |




---

### hasError

If a error message is set, then the form contains errors.<br/>
The error message is normally automatically set when running {@link validate} which is calling the method is set via {@link setValidationMethod}

```php
::hasError(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}* \tutomvc\core\form\{@link - setValidationMethod}* \tutomvc\core\form\{@link - validate}

---

### sanitizeID

Sanitizes a string to be appropriate for the id-attribute on HTML-elements.

```php
::sanitizeID( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### sanitizeName

Sanitizes a string to be appropriate for the name-attribute on HTML-elements.

```php
::sanitizeName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### matchElementName



```php
::matchElementName( string $elementName ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractNames



```php
::extractNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorName



```php
::extractAncestorName( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractAncestorIndex



```php
::extractAncestorIndex( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### extractGroupNames



```php
::extractGroupNames( string $elementName ): null|string
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$elementName` | **string** |  |




---

### parse

Expects fission data array.

```php
::parse( array $dataArray ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$dataArray` | **array** |  |




---

### clearError

Removes error message for user.

```php
::clearError(  )
```







---

### setLabel

Label / title.

```php
::setLabel( string $title )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$title` | **string** |  |




---

### getLabel



```php
::getLabel(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setLabel}

---

### setDescription

A short help text about this form element.

```php
::setDescription(  $description )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription



```php
::getDescription(  ): null|string
```






**See Also:**

* \tutomvc\core\form\{@link - setDescription}

---

### getFormElementAttributes

An array that contains all the attributes and attribute-data that the element will output.

```php
::getFormElementAttributes(  ): array
```







---

### getFormElementAttributesAsString



```php
::getFormElementAttributesAsString(  ): string
```






**See Also:**

* \tutomvc\core\form\FormElement::getFormElementAttributes() - Creates a string based on this array.

---

### output

Format and echo output HTML.

```php
::output(  )
```







---

### formatOutput



```php
::formatOutput(  )
```







---

### formatErrorMessageOutput

Generates div containing error message.

```php
::formatErrorMessageOutput(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### isSingle



```php
::isSingle(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setSingle}

---

### setSingle

Do not use. Use setMin() and setMax() instead.

```php
::setSingle( boolean $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **boolean** |  |



**See Also:**

* \tutomvc\core\form\groups\FissileFormGroup::setMaximumFissions() - setMin()

---

### getIndex



```php
::getIndex(  ): null|integer
```






**See Also:**

* \tutomvc\core\form\{@link - setIndex}

---

### setName



```php
::setName( string $name )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### getID

Returns a autogenerated ID that is a sanitized version of the element name.

```php
::getID(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - sanitizeID}* \tutomvc\core\form\{@link - getElementName}

---

### getDefaultValue



```php
::getDefaultValue(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setDefaultValue}

---

### setDefaultValue

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.

```php
::setDefaultValue( mixed $defaultValue )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$defaultValue` | **mixed** |  |




---

### hasParent

Is this a nested form element?

```php
::hasParent(  ): boolean
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getParentName



```php
::getParentName(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}

---

### getElementName

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.

```php
::getElementName(  ): string
```






**See Also:**

* \tutomvc\core\form\{@link - setParentName}* \tutomvc\core\form\{@link - setSingle}* \tutomvc\core\form\{@link - setIndex}

---

### getValidationMethod



```php
::getValidationMethod(  ): callable|null
```






**See Also:**

* \tutomvc\core\form\{@link - setValidationMethod}

---

### setValidationMethod

Possibility to validate the value of the FormElement through call_user_func_array.<br/>
The callable should return TRUE|NULL (if no errors are found) or a string with a error message on failure.<br/>
The callable will receive two arguments in following order:<br/>
1. The value<br/>
2. The object instance

```php
::setValidationMethod( callable $validationMethod )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$validationMethod` | **callable** |  |




---

### getErrorMessage



```php
::getErrorMessage(  ): mixed
```






**See Also:**

* \tutomvc\core\form\{@link - setErrorMessage}

---

### setErrorMessage

Error message for the user.

```php
::setErrorMessage( string $errorMessage )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$errorMessage` | **string** |  |




---

### getName



```php
::getName(  ): string
```







---

### resetFissions



```php
::resetFissions(  )
```







---

### count



```php
::count(  )
```







---

### switchToFission



```php
::switchToFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### hasReachedMax



```php
::hasReachedMax(  )
```







---

### getMaximumFissions



```php
::getMaximumFissions(  ): integer
```







---

### setMaximumFissions

Max amount of duplications.

```php
::setMaximumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### getMinimumFissions



```php
::getMinimumFissions(  ): integer
```







---

### setMinimumFissions

Minimum amount of duplications.

```php
::setMinimumFissions( integer $value )
```

A int lower than one equals to unlimited.


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **integer** |  |




---

### setCurrentValueToFission

Set current value to fissions at the specified index.

```php
::setCurrentValueToFission( null|integer $atIndex = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$atIndex` | **null&#124;integer** | Current index if NULL |




---

### setValueByFission



```php
::setValueByFission(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

### setFissionsValue



```php
::setFissionsValue(  $value )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$value` | **** |  |




---

### getFissionsValue



```php
::getFissionsValue(  $call_user_func = NULL )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **** |  |




---

### getFissionsValueFlatten



```php
::getFissionsValueFlatten( callable|null $call_user_func = NULL ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$call_user_func` | **callable&#124;null** |  |




---

### getFissionValueAt



```php
::getFissionValueAt(  $index )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$index` | **** |  |




---

