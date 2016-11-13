```php
	use tutomvc\wp\core\facade\Facade;

	/**
	 * Created by PhpStorm.
	 * User: johannesbuvnas
	 * Date: 26/11/15
	 * Time: 21:14
	 */
	class AppFacade extends Facade
	{
		const KEY                           = "com.surfears.app";
		const ENVIRONMENT_PRODUCTION        = "production";
		const ENVIRONMENT_DEVELOPMENT       = "development";
		const RECAPTCHA_SITE_KEY            = "6Le22xITAAAAACbWkj3fo7IjfneO2CCeqj5CKAbJ";
		const RECAPTCHA_SECRET              = "6Le22xITAAAAAO3o2NEirsnncF1J31anxfpgAkY2";
		const SHOPIFY_API_KEY               = "124f509b48f0d529df74930056ef4311";
		const SHOPIFY_PASSWORD              = "28070633617b820c1e78435b56bb5e7d";
		const SHOPIFY_SHARED_SECRET         = "0e58640fcf13523ffcfe2b6e1203bd8e";
		const SHOPIFY_COLLECTION_ID         = "18548721";
		const SHOPIFY_COLLECTION_ID_SPARE   = "27528989";
		const THEME_DEFAULT                 = "surfears";
		const THEME_EARLABS                 = "earlabs";
		const ADDON_SHOPIFY                 = "addon_shopify";
		const ADDON_NEWSLETTER_SUBSCRIPTION = "addon_newsletter_subscription";
		const ADDON_INVESTORS               = "addon_investors";

		static $environment;
		static $version;

		protected $_appSettings;

		function __construct()
		{
			parent::__construct( self::KEY );
		}

		/* EVENTS */
		function onRegister()
		{
			$pkg               = json_decode( file_get_contents( $this->getRoot( "package.json" ) ) );
			self::$environment = substr( $_SERVER[ 'SERVER_NAME' ], strlen( $_SERVER[ 'SERVER_NAME' ] ) - 3 ) == "dev" ? self::ENVIRONMENT_DEVELOPMENT : self::ENVIRONMENT_PRODUCTION;
			self::$version     = $pkg->version;

			switch ( self::$environment )
			{
				case self::ENVIRONMENT_DEVELOPMENT:

					error_reporting( E_ERROR );

					break;
				default:

					error_reporting( E_ERROR );

					break;
			}

			\tutomvc\wp\exception\ExceptionModule::getInstance();

			parent::onRegister();
		}

		function prepModel()
		{
			$this->registerProxy( new ShopifyProxy() );
			\tutomvc\wp\posttype\PostTypeModule::add( new DefaultPostType() );
			\tutomvc\wp\posttype\PostTypeModule::add( new DefaultPagePostType() );
			\tutomvc\wp\posttype\PostTypeModule::add( new FAQPostType() );
			\tutomvc\wp\posttype\PostTypeModule::add( new AmbassadorPostType() );
			if ( $this->hasNewsletterAddon() ) \tutomvc\wp\posttype\PostTypeModule::add( new NewsletterSubscriptionPostType() );
			if ( $this->hasInvestorsAddon() ) \tutomvc\wp\posttype\PostTypeModule::add( new InvestorPostType() );
			\tutomvc\wp\taxonomy\TaxonomyModule::add( new TagTaxonomy() );
			\tutomvc\wp\settings\SettingsModule::add( new AppSettings() );
			\tutomvc\wp\metabox\MetaBoxModule::add( new HeaderMetaBox() );
			\tutomvc\wp\metabox\MetaBoxModule::add( new AmbassadorMetaBox() );
			\tutomvc\wp\metabox\MetaBoxModule::add( new FrontPageMetaBox() );
			\tutomvc\wp\metabox\MetaBoxModule::add( new CarouselAttachmentMetaBox() );

			if ( is_admin() )
			{
				add_editor_style( $this->getStyle() );
			}
		}

		function prepController()
		{
			$this->registerCommand( "after_setup_theme", new AfterSetupThemeAction() );
			$this->registerCommand( "post_gallery", new GalleryFilter( 1, 3 ) );
			$this->registerCommand( "load_more_posts", new LoadMorePostsAjax() );
			$this->registerCommand( "sign_up_to_newsletter", new SignUpToNewsletterAjax() );
			$this->registerCommand( "contact_form_submission", new ContactFormSubmissionAjax() );
			$this->registerCommand( "embed_oembed_html", new OEMBEDHTMLFilter( 10, 4 ) );
			$this->registerCommand( "the_tags", new TheTagsFilter() );
			$this->registerCommand( "the_category", new TheTagsFilter() );
			$this->registerCommand( "tiny_mce_before_init", new TinyMCEBeforeInitFilter() );
			$this->registerCommand( "upload_mimes", new UploadMimesFilter() );

			if ( is_admin() )
			{
				$this->registerCommand( ExportSubscriptionsAction::NAME, new ExportSubscriptionsAction() );
			}
			else
			{
				add_filter( 'show_admin_bar', '__return_false' );
			}
		}

		/* SET AND GET */
		public function isEarLabsTheme()
		{
			return $this->getTheme() == self::THEME_EARLABS;
		}

		public function hasInvestorsAddon()
		{
			return $this->hasAddon( self::ADDON_INVESTORS );
		}

		public function hasShopifyAddon()
		{
			return $this->hasAddon( self::ADDON_SHOPIFY );
		}

		public function hasNewsletterAddon()
		{
			return $this->hasAddon( self::ADDON_NEWSLETTER_SUBSCRIPTION );
		}

		protected function hasAddon( $addonName )
		{
			if ( $this->getSettings( AppSettings::INPUT_ADDONS ) === FALSE || (is_array( $this->getSettings( AppSettings::INPUT_ADDONS ) ) && in_array( $addonName, $this->getSettings( AppSettings::INPUT_ADDONS ) )) ) return TRUE;

			return FALSE;
		}

		/**
		 * @return ShopifyProxy
		 */
		public function getShopifyProxy()
		{
			return $this->getProxy( ShopifyProxy::NAME );
		}

		public function getStyle()
		{
			if ( self::$environment == self::ENVIRONMENT_DEVELOPMENT )
			{
				return 'style_' . $this->getTheme() . '.css';
			}

			return 'style_' . $this->getTheme() . '.min.css';
		}

		public function getTheme()
		{
			return $this->getSettings( AppSettings::INPUT_THEME ) ? $this->getSettings( AppSettings::INPUT_THEME ) : self::THEME_DEFAULT;
		}

		/**
		 * @param string|null $param
		 *
		 * @return mixed
		 */
		public function getSettings( $param = NULL )
		{
			if ( empty($this->_appSettings) )
			{
				$this->_appSettings = get_option( AppSettings::NAME );
				$this->_appSettings = $this->_appSettings[ 0 ];
			}

			if ( is_string( $param ) )
			{
				return is_array( $this->_appSettings ) && array_key_exists( $param, $this->_appSettings ) ? $this->_appSettings[ $param ] : FALSE;
			}

			return $this->_appSettings;
		}
	}
```