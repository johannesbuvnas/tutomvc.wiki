tutomvc\wp\posttype\PostType
===============






* Class name: PostType
* Namespace: tutomvc\wp\posttype
* Parent class: [tutomvc\core\model\NameObject](tutomvc-core-model-NameObject.md)





Properties
----------


### $_args

    protected mixed $_args





* Visibility: **protected**


### $_columnsMap

    protected mixed $_columnsMap = array()





* Visibility: **protected**


### $_messages

    protected mixed $_messages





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



### getPublicSlug

    mixed tutomvc\wp\posttype\PostType::getPublicSlug($postTypeName)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $postTypeName **mixed**



### addColumn

    mixed tutomvc\wp\posttype\PostType::addColumn(\tutomvc\wp\core\model\vo\WPAdminColumn $column)





* Visibility: **public**


#### Arguments
* $column **[tutomvc\wp\core\model\vo\WPAdminColumn](tutomvc-wp-core-model-vo-WPAdminColumn.md)**



### setArg

    mixed tutomvc\wp\posttype\PostType::setArg($name, $value)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $value **mixed**



### getArg

    mixed tutomvc\wp\posttype\PostType::getArg($name)





* Visibility: **public**


#### Arguments
* $name **mixed**



### setArgs

    mixed tutomvc\wp\posttype\PostType::setArgs($arguments)





* Visibility: **public**


#### Arguments
* $arguments **mixed**



### getArgs

    mixed tutomvc\wp\posttype\PostType::getArgs()





* Visibility: **public**




### getMessages

    array|null tutomvc\wp\posttype\PostType::getMessages()





* Visibility: **public**




### setMessages

    mixed tutomvc\wp\posttype\PostType::setMessages(array $messages)





* Visibility: **public**


#### Arguments
* $messages **array**



### filter_insert_post_data

    array tutomvc\wp\posttype\PostType::filter_insert_post_data(array $data, array $postArray)

This hook is fired before data is saved for this post type.

Override for custom validation.

* Visibility: **public**


#### Arguments
* $data **array**
* $postArray **array** - &lt;p&gt;The $_POST array&lt;/p&gt;



### filter_default_title

    string tutomvc\wp\posttype\PostType::filter_default_title(string $title, \WP_Post $post)

Filter the default post title initially used in the "Write Post" form.



* Visibility: **public**


#### Arguments
* $title **string** - &lt;p&gt;Default post title.&lt;/p&gt;
* $post **WP_Post** - &lt;p&gt;Post object.&lt;/p&gt;



### filter_messages

    mixed tutomvc\wp\posttype\PostType::filter_messages($messages)





* Visibility: **public**


#### Arguments
* $messages **mixed**



### action_insert

    mixed tutomvc\wp\posttype\PostType::action_insert(integer $postID, \WP_Post $post, boolean $update)

Fires once a post has been saved.



* Visibility: **public**


#### Arguments
* $postID **integer** - &lt;p&gt;Post ID.&lt;/p&gt;
* $post **WP_Post** - &lt;p&gt;Post object.&lt;/p&gt;
* $update **boolean** - &lt;p&gt;Whether this is an existing post being updated or not.&lt;/p&gt;



### action_load_admin_page

    mixed tutomvc\wp\posttype\PostType::action_load_admin_page()





* Visibility: **public**




### action_save

    mixed tutomvc\wp\posttype\PostType::action_save($postID, $post, $update)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $post **mixed**
* $update **mixed**



### action_updated

    mixed tutomvc\wp\posttype\PostType::action_updated($postID, $postAfter, $postBefore)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $postAfter **mixed**
* $postBefore **mixed**



### action_pre_update

    mixed tutomvc\wp\posttype\PostType::action_pre_update($postID, $data)





* Visibility: **public**


#### Arguments
* $postID **mixed**
* $data **mixed**



### filter_manage_columns

    mixed tutomvc\wp\posttype\PostType::filter_manage_columns($columns)





* Visibility: **public**


#### Arguments
* $columns **mixed**



### filter_manage_sortable_columns

    mixed tutomvc\wp\posttype\PostType::filter_manage_sortable_columns($columns)





* Visibility: **public**


#### Arguments
* $columns **mixed**



### action_custom_column

    mixed tutomvc\wp\posttype\PostType::action_custom_column($columnName, $postID)





* Visibility: **public**


#### Arguments
* $columnName **mixed**
* $postID **mixed**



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


