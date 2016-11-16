###functions.php
```php
	namespace tutomvc\wp\theme;

	include 'vendor/autoload.php';
	\tutomvc\wp\TutoMVC::initialize();
	\tutomvc\wp\TutoMVC::startup( new \buvnas\core\AppFacade() );

	/**
	 * @return \buvnas\core\AppFacade
	 */
	function getFacade()
	{
		return \tutomvc\wp\core\facade\Facade::getInstance( \buvnas\core\AppFacade::KEY );
	}
```

---

###Facade.php

```php
	namespace buvnas\core;

	use buvnas\model\meta\FuelLogMetaBox;
	use buvnas\model\posttypes\DefaultPagePostType;
	use buvnas\model\posttypes\DefaultPostType;
	use buvnas\model\posttypes\FuelLogPostType;
	use buvnas\model\taxonomies\PostTagTaxonomy;
	use tutomvc\wp\core\facade\Facade;
	use tutomvc\wp\metabox\MetaBoxModule;
	use tutomvc\wp\posttype\PostTypeModule;
	use tutomvc\wp\taxonomy\TaxonomyModule;
	use tutomvc\wp\theme\posttypes\MarkdownPostType;

	class AppFacade extends Facade
	{
		const KEY = "com.buvnas.wptheme";

		function __construct()
		{
			parent::__construct( self::KEY );
		}

		function prepModel()
		{
			PostTypeModule::add( new DefaultPostType() );
			PostTypeModule::add( new DefaultPagePostType() );
			PostTypeModule::add( new FuelLogPostType() );
			PostTypeModule::add( new MarkdownPostType() );
			MetaBoxModule::add( new FuelLogMetaBox() );
			TaxonomyModule::add( new PostTagTaxonomy() );
			register_nav_menu( "main", "Main menu." );
		}
	}
```