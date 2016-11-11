tutomvc\wp\taxonomy\Taxonomy
===============






* Class name: Taxonomy
* Namespace: tutomvc\wp\taxonomy
* Parent class: [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)



Constants
----------


### CAPABILITY_CREATE_TERMS

    const CAPABILITY_CREATE_TERMS = "cap_create_terms"





Properties
----------


### $_objectTypes

    protected mixed $_objectTypes = array()





* Visibility: **protected**


### $_args

    protected mixed $_args = array()





* Visibility: **protected**


### $_columnsMap

    protected mixed $_columnsMap = array()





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



### wp_register

    mixed tutomvc\wp\taxonomy\Taxonomy::wp_register()





* Visibility: **public**




### wp_render

    mixed tutomvc\wp\taxonomy\Taxonomy::wp_render($post, $taxonomy)





* Visibility: **public**


#### Arguments
* $post **mixed**
* $taxonomy **mixed**



### wp_filter_manage_columns

    mixed tutomvc\wp\taxonomy\Taxonomy::wp_filter_manage_columns($columns)





* Visibility: **public**


#### Arguments
* $columns **mixed**



### wp_action_manage_custom_column

    mixed tutomvc\wp\taxonomy\Taxonomy::wp_action_manage_custom_column($out, $columnName, $termID)





* Visibility: **public**


#### Arguments
* $out **mixed**
* $columnName **mixed**
* $termID **mixed**



### addColumn

    mixed tutomvc\wp\taxonomy\Taxonomy::addColumn(\tutomvc\wp\taxonomy\WPAdminTaxonomyColumn $column)





* Visibility: **public**


#### Arguments
* $column **[tutomvc\wp\taxonomy\WPAdminTaxonomyColumn](tutomvc-wp-taxonomy-WPAdminTaxonomyColumn.md)**



### getColumn

    null|\tutomvc\wp\core\model\vo\WPAdminColumn tutomvc\wp\taxonomy\Taxonomy::getColumn($columnName)





* Visibility: **public**


#### Arguments
* $columnName **mixed**



### getObjectTypes

    array tutomvc\wp\taxonomy\Taxonomy::getObjectTypes()





* Visibility: **public**




### setObjectTypes

    mixed tutomvc\wp\taxonomy\Taxonomy::setObjectTypes(array $objectTypes)





* Visibility: **public**


#### Arguments
* $objectTypes **array**



### getArgs

    array tutomvc\wp\taxonomy\Taxonomy::getArgs()





* Visibility: **public**




### setArgs

    \tutomvc\wp\taxonomy\Taxonomy tutomvc\wp\taxonomy\Taxonomy::setArgs(array $args)





* Visibility: **public**


#### Arguments
* $args **array**



### setArg

    \tutomvc\wp\taxonomy\Taxonomy tutomvc\wp\taxonomy\Taxonomy::setArg(string $arg, mixed $value)





* Visibility: **public**


#### Arguments
* $arg **string**
* $value **mixed**



### getArg

    mixed tutomvc\wp\taxonomy\Taxonomy::getArg($arg)





* Visibility: **public**


#### Arguments
* $arg **mixed**



### getName

    string tutomvc\core\model\NameObject::getName()





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)




### setName

    \tutomvc\core\model\NameObject tutomvc\core\model\NameObject::setName(string $name)





* Visibility: **public**
* This method is defined by [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)


#### Arguments
* $name **string**


