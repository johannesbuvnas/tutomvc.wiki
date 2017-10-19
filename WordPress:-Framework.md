This is how you would setup your theme folder with Tuto MVC as a framework.

### functions.php
Keep the functions-file clean, setup your hooks and logic in your application facade.

```php
namespace tutomvc\wp\theme;
use tutomvc\wp\core\facade\Facade;
use tutomvc\wp\TutoMVC;

// Composer
include 'vendor/autoload.php';
// Tell the framework to initialize here, in the root of the theme folder
TutoMVC::initialize();
// Start our application
TutoMVC::startup(new AppFacade());

/**
 * A global method to easy access our application.
 * @return \tutomvc\wp\theme\AppFacade
 */
function getFacade()
{
    return Facade::getInstance(AppFacade::KEY);
}
```

### src/php/AppFacade.php

```php
namespace tutomvc\wp\theme;

use tutomvc\wp\adminmenu\AdminMenuModule;
use tutomvc\wp\core\facade\Facade;
use tutomvc\wp\metabox\MetaBoxModule;
use tutomvc\wp\posttype\PostTypeModule;
use tutomvc\wp\settings\SettingsModule;
use tutomvc\wp\taxonomy\TaxonomyModule;
use tutomvc\wp\theme\adminmenu\AppSettingsAdminMenuPage;
use tutomvc\wp\theme\controller\filters\TheContentFilter;
use tutomvc\wp\theme\controller\actions\AfterSwitchThemeAction;
use tutomvc\wp\theme\model\posttypes\FuelLogPostType;
use tutomvc\wp\theme\model\settings\AppSettings;
use tutomvc\wp\theme\model\taxonomies\PostTagTaxonomy;

class AppFacade extends Facade
{
    const KEY = "com.tutomvc.wp.theme";
    
    function __construct()
    {
        parent::__construct(self::KEY);
    }
    
    function prepModel()
    {
        PostTypeModule::add(new FuelLogPostType());
        MetaBoxModule::add(new FuelLogMetaBox());
        TaxonomyModule::add(new PostTagTaxonomy());
        SettingsModule::add(new AppSettings());
        
        if (is_admin()) {
            add_editor_style($this->getURL("dist/main.css"));
            AdminMenuModule::addPage(new AppSettingsAdminMenuPage());
        }
    }
    
    function prepController()
    {
        // My theme setup action
        $this->registerCommand("after_switch_theme", new AfterSwitchThemeAction());        
        $this->registerCommand("the_content", new TheContentFilter());
    }
}
```