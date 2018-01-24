The child theme of the Boilerplate operates on the same principle as the standard Wordpress child theme. The installation process starts installing the starter repository https://github.com/justcoded/wordpress-starter

1. After installing WordPress starter, you should install theme. It's will be parent theme.

composer wp:theme

2. You should copy theme and rename it as child.
Rename it in the style.css file.
change:
 - Theme Name: Child theme name
 - Description: 
 - Template: parent_theme_name
 - Text Domain: child_textdomain

4. Replace in child theme in Name Spaces first folder to ChildTheme (as project name)

5. In functions.php child theme change _theme_starter() function, change namespaces

```php
function acf_clean_theme_starter() {
	new \JustCoded\WP\Framework\Autoload( 'WpClean\Theme', get_template_directory() . '/app' );
	new \JustCoded\WP\Framework\Autoload( 'WpCleanChild\Theme', get_stylesheet_directory() . '/app' );

	$theme    = \WpCleanChild\Theme\Theme::instance();
	$settings = \WpCleanChild\Theme\Admin\Theme_Settings::instance();
}	

// to load css and js change register assets function

public function register_assets() {
	// Stylesheets.
	$this->register_assets_css( array(
		'styles2.css',
	), array(), get_stylesheet_directory_uri() . '/assets/css/' );

	// Scripts.
	$this->register_assets_scripts( array(
		'jquery.main.js',
	), array( 'jquery' ), get_stylesheet_directory_uri() . '/assets/js/' );

	if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
		wp_enqueue_script( 'comment-reply' );
	}
}

```

6. Child theme will include parent theme widgets, css, js


**************************
**Next:** 
[Extending Boilerplate](Extending-Boilerplate)
