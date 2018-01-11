## Files Structure

The organization of a theme is very similar to a modern PHP Frameworks. 
All code is divided into 5 main parts:

* `app/` - contains object-oriented code for all theme features and data providers
* `inc/` - contains simple functions, which are required inside the theme (like helpers or template functions)
* `views/` - theme templates
* `assets/` - theme public files like css and javascript
* `config/` _(optional)_ - different configuration data 

Theme root looks like this:

	├── app/                    # → Main theme code should be added here
	├── assets/                 # → Public assets should be placed here
	├── config/                 # → Specific configuration files for 3d-party plugins/libraries
	├── inc/                    # → Simple functions, which are not related to a specific component
	├── views/                  # → Templates
	│
    ├── .htaccess               # → Security: deny access to a theme codebase
    ├── style.css               # → Theme declaration file
    ├── index.php               # → Theme Wrapper launcher
    ├── functions.php           # → Theme features loader, only requires all theme features
    ├── requirements.php        # → Requirements checker 
    └── woocommerce.php         # → WooCommerce plugin compatibility (loads from /views/woocommerce/*)

## `assets` folder

Assets are public downloadable resources such as CSS, JavaScript, fonts and images. 

Theme doesn't have any gulp/webpack json settings here, because we prefer to keep theme assets 
clean and do not overload it with source SCSS files or a lot of javascript libraries.

We usually develop nice, responsive html/css code separately based on our [web starter kit](https://github.com/justcoded/web-starter-kit). 
It has a lot of tools inside and we don't see any reasons to merge this web starter kit with WordPress theme.
This allows to speed up theme development using several developers for creating high-quality HTML/CSS and WordPress code/template.

Example of assets folder structure:

	│
	├── assets/                 # → Public assets should be placed here
	│   ├── css/
	│   ├── js/
	│   ├── images/
	│   ├── fonts/
	│   └── .htaccess           # → Security: allow access to public files
	│

## `app` code base

`app` folder contains all theme custom features and data-related logic code. Each theme component 
is represented by independent class object, one class definition per file. 
We group classes based on their type (Post type, taxonomy, model, widget) or logical meaning 
(Supports, Web, Admin). So default `app` structure looks as follows:

	│
	├── app/                    # → Main theme code should be added here
	│   ├── Admin/              # → Custom Dashboard features
	│   │   └── ThemeSettings.php       # → Theme Settings page based on Titan Admin Panels
	│   ├── Models/             # → Page/Section data providers
	│   │   └── {Some_Data_Object}.php      # → Section-based data models
	│   ├── Post_Type/          # → Registration of Custom Post Types
	│   │   └── {Some_Post_Type}.php        # → List of Custom Post Types
	│   ├── Taxonomy/           # → Registration of custom Taxonomies
	│   │   └── {Some_Taxonomy}.php         # → List of Taxonomies
	│   ├── Widgets/            # → Custom theme widgets
	│   │   └── {Some_Widget}.php           # → List of custom Widgets
	│   ├── Supports/           # → 3d-party plugins support hooks/feautres
	│   │   └── Autoptimize.php         # → CSS/JS cache/combine advanced configuration
	│   └── Theme.php           # → Main theme class, which registers all other components
	│

Theme is loaded inside `functions.php`. During the code execution we create a singleton instance of a
`Theme` class object, which is defined inside `app/Theme.php`. This class do pretty standard things,
like describing sidebars, widgets, post types, image sizes, etc.

All classes are included with lazy load technique ([spl autoload](http://php.net/manual/en/language.oop5.autoload.php)).
So code is loaded "on demand", only when it is required.

_All `app` code is object-oriented and we follow latest best practices for using object-oriented code inside a WordPress.
You can find main principles we use at the end of this article._ 

## `inc` folder

Some cases still require simple functions like helpers, generic hooks registration or some html-related 
template print functions. We moved them to a separate folder, called `inc`:

	│
	├── inc/                    # → Simple functions, which are not related to a specific component
	│   ├── helpers.php         # → Helper functions like data formatters or adapter functions
	│   ├── hooks.php           # → Registering some template related hooks (like body class logic, etc.) 
	│   └── template-funcs.php  # → "The"-loop related functions (like posted_on(), etc.)
	│

## `views` templates

All templates is moved to a separate folder, called `views` (modern name of php templates, used inside 
PHP Frameworks). Views templates can inherit each other.

Default views folder has such required folders:

	│
	├── views/                  # → Templates
	│   ├── layouts/            # → Template wrapper templates
	│   │   ├── html.php            # → Base <html> tags wrapper
	│   │   └── main.php            # → Default layout with header, footer and sidebar
	│   ├── partials/           # → Generic templates similar for several templates, section-independent 
	│   │   ├── header.php          # → Usual header template
	│   │   ├── footer.php          # → Usual footer template
	│   │   └── sidebar.php         # → Usual sidebar template
	│   ├── page/               # → Page templates (like front-page, page-*, etc.)
	│   ├── post/               # → Post templates (like index, archive, single, etc.)
	│   └── search/             # → Search templates
	│

**************************

# Object-Oriented Code for WordPress

Object-Oriented code has a lot of advantages over old procedural code style. A lot of WordPress developers
are already using these principles to build their themes and plugins.

If you are new to OOP we recommend to read some articles about it first:
- [WPMUDEV](https://premium.wpmudev.org/blog/advanced-wordpress-development-introduction-to-oop/)
- [Envato Tuts+](https://code.tutsplus.com/series/object-oriented-programming-in-wordpress--cms-699)
- [WP Engine](https://wpengine.com/resources/ultimate-guide-object-oriented-php-wordpress-developer/)

**Object-oriented architecture** (based on [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design))):

- One PHP source file per class definition
- One class should represent one feature or component (however can include other classes if needed)
- Group class files in folder by logic meaning (Post type, Model, Taxonomy, etc.)
- Use namespaces to keep class names clean
- We follow WordPress Coding Standards for class naming, however we follow PSR-2 standard in file naming
(because it's easier to read/navigate component names as file names) 

**Classes structure principles**

- If your class registers any hooks - it should implement Singleton design pattern _(to be able to remove hook if necessary)_
- All hooks should be registered in class construct method and take public method of current object as a callback parameter
- Hooks registration is activated by creating a class instance somewhere in the code

Hooks registration object-oriented example:

```php
<?php
namespace MyVendor\MyPackage\Admin;

use JustCoded\WP\Framework\Objects\Singleton;

class Hello_World_Page {
	use Singleton;

	protected function __construct() {
		add_action( 'admin_menu', array($this,'admin_menu') );
	}

	public function admin_menu() {
		add_options_page( 'My Options', 'My Options', 'manage_options', 'my-feature', array($this, 'render_page') );
	}
	
	public function render_page() {
		echo 'Hello World!';
	}
}

// create an instance and run hooks registration.
Hello_World_Page::instance();

```

**************************
**Next:** 
[Theme Setup](Theme-Setup)
