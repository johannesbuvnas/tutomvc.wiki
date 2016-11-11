tutomvc\core\form\inputs\SelectPickerFormInput
===============

Advanced select-element with search ability. Dependant on external javascript library. Good dropdown with ability to customize.




* Class name: SelectPickerFormInput
* Namespace: tutomvc\core\form\inputs
* Parent class: [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)



Constants
----------


### TYPE_TEXT

    const TYPE_TEXT = "text"





### TYPE_PASSWORD

    const TYPE_PASSWORD = "password"





### TYPE_HIDDEN

    const TYPE_HIDDEN = "hidden"





### TYPE_DATE

    const TYPE_DATE = "date"





### TYPE_DATETIME

    const TYPE_DATETIME = "datetime"





### TYPE_NUMBER

    const TYPE_NUMBER = "number"





### TYPE_FILE

    const TYPE_FILE = "file"





### TYPE_BUTTON

    const TYPE_BUTTON = "button"





### TYPE_CHECKBOX

    const TYPE_CHECKBOX = "checkbox"





### TYPE_COLOR

    const TYPE_COLOR = "color"





### TYPE_DATETIME_LOCAL

    const TYPE_DATETIME_LOCAL = "datetime-local "





### TYPE_EMAIL

    const TYPE_EMAIL = "email"





### TYPE_IMAGE

    const TYPE_IMAGE = "image"





### TYPE_MONTH

    const TYPE_MONTH = "month"





### TYPE_RADIO

    const TYPE_RADIO = "radio"





### TYPE_RANGE

    const TYPE_RANGE = "range"





### TYPE_RESET

    const TYPE_RESET = "reset"





### TYPE_SEARCH

    const TYPE_SEARCH = "search"





### TYPE_SUBMIT

    const TYPE_SUBMIT = "submit"





### TYPE_TEL

    const TYPE_TEL = "tel"





### TYPE_TIME

    const TYPE_TIME = "time"





### TYPE_URL

    const TYPE_URL = "url"





### TYPE_WEEK

    const TYPE_WEEK = "week"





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


### $_liveSearchEnabled

    protected mixed $_liveSearchEnabled = FALSE





* Visibility: **protected**


### $_size

    protected mixed $_size





* Visibility: **protected**


### $_optionsSubtextMap

    protected mixed $_optionsSubtextMap = array()





* Visibility: **protected**


### $_optionsContentMap

    protected mixed $_optionsContentMap = array()





* Visibility: **protected**


### $_showSubtext

    protected mixed $_showSubtext = TRUE





* Visibility: **protected**


### $_options

    protected mixed $_options = array()





* Visibility: **protected**


### $_optionsDisabledMap

    protected mixed $_optionsDisabledMap = array()





* Visibility: **protected**


### $_optionTitleMap

    protected mixed $_optionTitleMap = array()





* Visibility: **protected**


### $_autocomplete

    protected mixed $_autocomplete = FALSE





* Visibility: **protected**


### $_autofocus

    protected mixed $_autofocus = FALSE





* Visibility: **protected**


### $_required

    protected mixed $_required = FALSE





* Visibility: **protected**


### $_checked

    protected mixed $_checked = FALSE





* Visibility: **protected**


### $_disabled

    protected mixed $_disabled = FALSE





* Visibility: **protected**


### $_readOnly

    protected mixed $_readOnly = FALSE





* Visibility: **protected**


### $_type

    protected mixed $_type





* Visibility: **protected**


### $_placeholder

    protected mixed $_placeholder





* Visibility: **protected**


### $_accept

    protected mixed $_accept





* Visibility: **protected**


### $_min

    protected mixed $_min





* Visibility: **protected**


### $_max

    protected mixed $_max





* Visibility: **protected**


### $_maxlength

    protected mixed $_maxlength





* Visibility: **protected**


### $_pattern

    protected mixed $_pattern





* Visibility: **protected**


### $_alt

    protected mixed $_alt





* Visibility: **protected**


### $_src

    protected mixed $_src





* Visibility: **protected**


### $_step

    protected mixed $_step





* Visibility: **protected**


### $_width

    protected mixed $_width





* Visibility: **protected**


### $_height

    protected mixed $_height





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


### setOptionSubtext

    mixed tutomvc\core\form\inputs\SelectPickerFormInput::setOptionSubtext($optionValue, $subtext)





* Visibility: **public**


#### Arguments
* $optionValue **mixed**
* $subtext **mixed**



### setOptionContent

    mixed tutomvc\core\form\inputs\SelectPickerFormInput::setOptionContent($optionValue, $content)





* Visibility: **public**


#### Arguments
* $optionValue **mixed**
* $content **mixed**



### getOptionElement

    string tutomvc\core\form\inputs\SelectFormInput::getOptionElement($label, $value)

Generates the option HTML element.



* Visibility: **protected**
* This method is defined by [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)


#### Arguments
* $label **mixed**
* $value **mixed**



### getFormElementAttributes

    array tutomvc\core\form\FormElement::getFormElementAttributes()

An array that contains all the attributes and attribute-data that the element will output.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getFormElement

    string tutomvc\core\form\FormElement::getFormElement()

Generates HTML for form-element. Normally a input-element with type-attr. Or textarea, select, etc.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### isLiveSearchEnabled

    boolean tutomvc\core\form\inputs\SelectPickerFormInput::isLiveSearchEnabled()





* Visibility: **public**




### setLiveSearchEnabled

    \tutomvc\core\form\inputs\SelectPickerFormInput tutomvc\core\form\inputs\SelectPickerFormInput::setLiveSearchEnabled(boolean $_liveSearchEnabled)





* Visibility: **public**


#### Arguments
* $_liveSearchEnabled **boolean**



### isShowSubtext

    boolean tutomvc\core\form\inputs\SelectPickerFormInput::isShowSubtext()





* Visibility: **public**




### setShowSubtext

    mixed tutomvc\core\form\inputs\SelectPickerFormInput::setShowSubtext(boolean $showSubtext)





* Visibility: **public**


#### Arguments
* $showSubtext **boolean**



### __construct

    mixed tutomvc\core\model\NameObject::__construct($name)





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)


#### Arguments
* $name **mixed**



### addOption

    \tutomvc\core\form\inputs\SelectFormInput tutomvc\core\form\inputs\SelectFormInput::addOption($label, $value, null $groupLabel, null $title, boolean $disabled)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)


#### Arguments
* $label **mixed**
* $value **mixed**
* $groupLabel **null**
* $title **null**
* $disabled **boolean**



### removeOption

    mixed tutomvc\core\form\inputs\SelectFormInput::removeOption($optionValue)

Remove single option.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)


#### Arguments
* $optionValue **mixed**



### removeOptions

    mixed tutomvc\core\form\inputs\SelectFormInput::removeOptions()

Remove all options.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)




### getOptions

    array tutomvc\core\form\inputs\SelectFormInput::getOptions()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)




### setDefaultValue

    \tutomvc\core\form\FormElement tutomvc\core\form\FormElement::setDefaultValue(mixed $defaultValue)

If {@link _value} equals NULL, this value will be returned as default by {@link getValue}.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)


#### Arguments
* $defaultValue **mixed**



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



### isValueSet

    boolean tutomvc\core\form\inputs\SelectFormInput::isValueSet(string $value)





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\SelectFormInput](tutomvc-core-form-inputs-SelectFormInput.md)


#### Arguments
* $value **string**



### getElement

    string tutomvc\core\form\FormElement::getElement()

Generates the HTML for output. Including header-, error-, form- and footer- element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




### getElementName

    string tutomvc\core\form\FormElement::getElementName()

The name-attr of the form element. It is autogenerated based on parent names, if it's a single-valued-form-element, and index-value.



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




### getType

    string tutomvc\core\form\inputs\FormInput::getType()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setType

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setType(string $type)

The type-attr of the element.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $type **string**



### isReadOnly

    boolean tutomvc\core\form\inputs\FormInput::isReadOnly()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setReadOnly

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setReadOnly(boolean $readOnly)

Will add the readonly-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $readOnly **boolean**



### getPlaceholder

    string tutomvc\core\form\inputs\FormInput::getPlaceholder()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setPlaceholder

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setPlaceholder(string $placeholder)

Will add the placeholder-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $placeholder **string**



### getAccept

    mixed tutomvc\core\form\inputs\FormInput::getAccept()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setAccept

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setAccept(string $accept)

Specifies the types of files acceptable. Only if type is set to "file".



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $accept **string** - &lt;p&gt;file_extension | audio/&lt;em&gt; video/&lt;/em&gt; image/* | media_type&lt;/p&gt;



### isAutocomplete

    boolean tutomvc\core\form\inputs\FormInput::isAutocomplete()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setAutocomplete

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setAutocomplete(boolean $autocomplete)

Will add the autocomplete-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $autocomplete **boolean**



### getSubmittedFile

    null|array tutomvc\core\form\inputs\FormInput::getSubmittedFile()

Look for the element name in $_FILES IF this is a file-input-type.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### isAutofocus

    boolean tutomvc\core\form\inputs\FormInput::isAutofocus()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setAutofocus

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setAutofocus(boolean $autofocus)

Will add the autofocus-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $autofocus **boolean**



### getMin

    mixed tutomvc\core\form\inputs\FormInput::getMin()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setMin

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setMin(\tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $min)

Will add the min-attr for date- and number-type.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $min **tutomvc\core\form\inputs\number|tutomvc\core\form\inputs\date**



### getMax

    mixed tutomvc\core\form\inputs\FormInput::getMax()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setMax

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setMax(\tutomvc\core\form\inputs\number|\tutomvc\core\form\inputs\date $max)

Will add the max-attr for date- and number-type.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $max **tutomvc\core\form\inputs\number|tutomvc\core\form\inputs\date**



### getMaxlength

    mixed tutomvc\core\form\inputs\FormInput::getMaxlength()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setMaxlength

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setMaxlength(\tutomvc\core\form\inputs\number $maxlength)

Will add the maxlength-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $maxlength **tutomvc\core\form\inputs\number**



### isMultiple

    mixed tutomvc\core\form\inputs\FormInput::isMultiple()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setMultiple

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setMultiple(boolean $multiple)

Will add the multiple-attr and manipulate {@link setSingle}



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $multiple **boolean**



### getPattern

    mixed tutomvc\core\form\inputs\FormInput::getPattern()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setPattern

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setPattern(\tutomvc\core\form\inputs\regexp $pattern)

Will add the pattern-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $pattern **tutomvc\core\form\inputs\regexp**



### isRequired

    boolean tutomvc\core\form\inputs\FormInput::isRequired()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setRequired

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setRequired(boolean $required)

Will add the required-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $required **boolean**



### getAlt

    mixed tutomvc\core\form\inputs\FormInput::getAlt()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setAlt

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setAlt(string $alt)

Specifies an alternate text for images (only for type="image")



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $alt **string**



### isChecked

    boolean tutomvc\core\form\inputs\FormInput::isChecked()

For checkboxes.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### isDisabled

    boolean tutomvc\core\form\inputs\FormInput::isDisabled()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setDisabled

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setDisabled(boolean $disabled)

Will add the disabled-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $disabled **boolean**



### getSize

    \tutomvc\core\form\inputs\number tutomvc\core\form\inputs\FormInput::getSize()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setSize

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setSize(\tutomvc\core\form\inputs\number $size)

Specifies the width, in characters.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $size **tutomvc\core\form\inputs\number**



### getSrc

    string|null tutomvc\core\form\inputs\FormInput::getSrc()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setSrc

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setSrc(string $src)

Specifies the URL of the image to use as a submit button (only for type="image")
Will add the src-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $src **string**



### getStep

    mixed tutomvc\core\form\inputs\FormInput::getStep()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setStep

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setStep(mixed $step)

Specifies the legal number intervals for an input field.

Will add the step-attr.

* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $step **mixed**



### getWidth

    mixed tutomvc\core\form\inputs\FormInput::getWidth()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setWidth

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setWidth(mixed $width)

Specifies the width of an input-element (only for type="image")
Will add the width-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $width **mixed** - &lt;p&gt;Pixels&lt;/p&gt;



### getHeight

    mixed tutomvc\core\form\inputs\FormInput::getHeight()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)




### setHeight

    \tutomvc\core\form\inputs\FormInput tutomvc\core\form\inputs\FormInput::setHeight(mixed $height)

Specifies the height of an input-element (only for type="image")
Will add the height-attr.



* Visibility: **public**
* This method is defined by [tutomvc\core\form\inputs\FormInput](tutomvc-core-form-inputs-FormInput.md)


#### Arguments
* $height **mixed** - &lt;p&gt;Pixels&lt;/p&gt;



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




### getDefaultValue

    mixed tutomvc\core\form\FormElement::getDefaultValue()





* Visibility: **public**
* This method is defined by [tutomvc\core\form\FormElement](tutomvc-core-form-FormElement.md)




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



### getName

    string tutomvc\core\model\NameObject::getName()





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)



