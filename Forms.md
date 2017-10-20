### HTML Forms as PHP Objects

This library started because I wanted a easier way to handle `<form></form>` and it's data.

You can parse the `$_POST` and then validate, manipulate or render it again with or without error messages.

### Example

Following code will output a fully functional little form.

```html
<form method="POST">
    <?php
        $formGroup = new MyFormGroup();
        if ( !empty( $_POST ) )
        {
            $formGroup->parse( $_POST );
            $formGroup->validate();
            if ( !$formGroup->hasError() )
            {
                echo '<div class="alert alert-success" role="alert">Everything is OK!</div>';
            }
        }
        echo $formGroup->getElement();
    ?>
    <button class="btn btn-primary" type="submit">Submit</button>
</form>
```

![Example FormGroup](http://tutomvc.com/wp-content/uploads/2017/10/Screen-Shot-2017-10-20-at-14.10.05.png)

**.. we put something in and hit submit..**

![Example FormGroup input](http://tutomvc.com/wp-content/uploads/2017/10/Screen-Shot-2017-10-20-at-14.05.21.png)

**oops! not a valid email**

![Example FormGroup error](http://tutomvc.com/wp-content/uploads/2017/10/Screen-Shot-2017-10-20-at-14.05.56.png)

**All systems go!**

![Example FormGroup success](http://tutomvc.com/wp-content/uploads/2017/10/Screen-Shot-2017-10-20-at-14.07.23.png)

**MyFormGroup class**

```php
	use tutomvc\core\form\groups\FormGroup;
	use tutomvc\core\form\groups\FormInputGroup;
	use tutomvc\core\form\inputs\FormInput;
	use tutomvc\core\form\inputs\FormInputAddon;

	class MyFormGroup extends FormGroup
	{
		const NAME               = "my_form_group";
		const INPUT_TEXT         = "text";
		const GROUP_EMAIL        = "email";
		const GROUP_EMAIL_NAME   = "email_name";
		const GROUP_EMAIL_DOMAIN = "email_domain";
		const GROUP_EMAIL_TLD    = "email_tld";

		function __construct()
		{
			parent::__construct( self::NAME, "My form group", "Here I could explain this a bit more." );

			// Just a normal and fancy text-input
			$this->addFormElement( new FormInput( self::INPUT_TEXT, "Default text", "Type something fancy! This field won't be validated." ) );

			/** @var FormInputGroup $inputGroup */
			$inputGroup = $this->addFormElement( new FormInputGroup( self::GROUP_EMAIL, "Email", "Must be a valid email address." ) );
			// Set a method that checks that the inputted email is valid
			$inputGroup->setValidationMethod( array($this, "validateEmailFormGroup") );

			// Adding email part input
			$inputGroup->addFormElement( new FormInput( self::GROUP_EMAIL_NAME, NULL ) )
			           ->setPlaceholder( "Name" );

			// Adding @
			$inputGroup->addFormElement( new FormInputAddon( "@" ) );

			// Adding email domain input
			$inputGroup->addFormElement( new FormInput( self::GROUP_EMAIL_DOMAIN, NULL ) )
			           ->setPlaceholder( "Domain" )
			           ->setDefaultValue( "gmail" );

			// Adding .
			$inputGroup->addFormElement( new FormInputAddon( "." ) );

			// Adding top level domain input
			$inputGroup->addFormElement( new FormInput( self::GROUP_EMAIL_TLD, NULL ) )
			           ->setPlaceholder( "TLD" )
			           ->setDefaultValue( "com" );
		}

		function validateEmailFormGroup( $formElement, $value )
		{
			/** @var FormGroup $formElement */
			$email = $formElement->findFormElementByName( self::GROUP_EMAIL_NAME )->getValue();
			$email = $email . "@";
			$email = $email . $formElement->findFormElementByName( self::GROUP_EMAIL_DOMAIN )->getValue();
			$email = $email . ".";
			$email = $email . $formElement->findFormElementByName( self::GROUP_EMAIL_TLD )->getValue();

			if ( filter_var( $email, FILTER_VALIDATE_EMAIL ) === FALSE ) return "Not an email.";

			return TRUE;
		}
	}
```

**What if we press submit?**

We can validate the data when we press submit. If it's valid or invalid we need to notify the user.

So we change our code a bit:

```html
<form method="POST">
```
```php
    <?php
        $formGroup = new MyFormGroup();
        if ( !empty( $_POST ) )
        {
            $formGroup->parse( $_POST );
            $formGroup->validate();
            if ( !$formGroup->hasError() )
            {
                echo '<div class="alert alert-success" role="alert">Everything is OK!</div>';
            }
        }
        echo $formGroup->getElement();
    ?>
```
```html
    <button class="btn btn-primary" type="submit">Submit</button>
</form>
```
