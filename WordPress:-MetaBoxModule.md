###Make custom metaboxes for custom- or native post types

One of the first plugins I ever needed to install when I started develop my own WordPress themes was a plugin for adding metaboxes to post types.

The plugins I found had well developed interfaces for creating metaboxes through the admin settings page - but had very poor API structure, if any, for handling my metaboxes in my code.

Other plugins have somewhat an API but you'll have to setup and define your meta boxes through arrays.. Which sucks in my opinion. I much rather code my meta boxes in a object oriented manner.

Besides - whenever I moved my theme to a new WordPress installation - my metaboxes would never follow because they were setup by the settings page and not in the theme code.

**This module will help you develop your own metaboxes and make sure they stay a part of your theme code.**

Start by creating your own class that extends the [MetaBox-class](http://api.tutomvc.com/class-tutomvc.wp.metabox.MetaBox.html).

###src/php/model/meta/FuelLogMetabox.php

In this example I've created a `FuelLogMetaBox` that will show in my custom post type `FuelLogPostType`.

*It's a log I keep whenever I fuel my car to calculate fuel economy :)*

```php
namespace tutomvc\wp\theme\model\meta;

use tutomvc\wp\theme\model\meta\inputs\TacometerFormInputGroup;
use tutomvc\wp\theme\model\posttypes\FuelLogPostType;
use tutomvc\core\form\inputs\FormInput;
use tutomvc\core\form\inputs\TextAreaFormInput;
use tutomvc\wp\metabox\MetaBox;
use tutomvc\wp\metabox\MetaBoxModule;

class FuelLogMetaBox extends MetaBox
{
    const NAME = "fuel_log_meta";
    const INPUT_LITRES = "litres";
    const INPUT_PRICE = "price";
    const INPUT_NOTES = "notes";
    
    function __construct()
    {
        parent::__construct(self::NAME, "Log", NULL, FuelLogPostType::NAME, 1, 1, MetaBox::CONTEXT_NORMAL, MetaBox::PRIORITY_HIGH);
        $this->addFormElement(new TacometerFormInputGroup());
        /** @var FormInput $litres */
        $litres = $this->addFormElement(new FormInput(self::INPUT_LITRES, "Tankat, liter", NULL, FormInput::TYPE_NUMBER));
        $litres->setStep(".01");
        $this->addFormElement(new FormInput(self::INPUT_PRICE, "SEK / Liter", NULL, FormInput::TYPE_NUMBER));
        $this->addFormElement(new TextAreaFormInput(self::INPUT_NOTES, "Noteringar"));
    }
}
```

Register/add your metabox to the MetaBoxModule and it will automatically register it with WordPress hooks etc.

```php
use tutomvc\wp\metabox\MetaBoxModule;

MetaBoxModule::add(new FuelLogMetaBox());
```

Now it will show up when editing my fuel log:

![Metabox](http://tutomvc.com/wp-content/uploads/2017/01/Screen-Shot-2017-01-04-at-13.26.18.png)

##Retrieve all meta

Use WordPress native method or use the MetaBoxModule to retrieve **all** your meta.

```php
use tutomvc\wp\metabox\MetaBoxModule;

// Native WordPress method
get_post_meta( $postID, FuelLogMetaBox::NAME );

// MetaBoxModule
MetaBoxModule::getWPPostMetaByName( $postID, FuelLogMetaBox::NAME );
```

Both will return the same nested array:

```php
Array
(
    [0] => Array
        (
            [tacometer] => Array
                (
                    [tacometer_begin] => 329424
                    [-] => 
                    [tacometer_end] => 329740
                    [km] => 
                )

            [litres] => 36.26
            [price] => 
            [notes] => - Drove a lot of highway
- Filled up oil
        )

)
```

##Retrieve a single input value

Use the MetaBoxModule to retrieve **single input value from your metabox**.

```php
use tutomvc\wp\metabox\MetaBoxModule;

MetaBoxModule::getWPPostMetaByName( $postID, FuelLogMetaBox::NAME, FuelLogMetaBox::INPUT_LITRES )
```

Simply returns a string `36.26`.