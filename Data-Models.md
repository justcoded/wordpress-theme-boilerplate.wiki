Data models are used to get data, run query with different parameters, etc. To sum up they used to 
separate application **Data layer** from **View layer**.

We recommend to keep Models small and group data functions in Models by such criteria:

* The page, where these data queries used (example: Homepage).
* The section of the site (example: Portfolio - can have methods, which are required in all portfolio block all over the site)

Models help us to keep templates clean from business logic and data queries.

_Example: We have list of partners on the Homepage (or list of Team members). To not overload our
template code with writing WP_Query call - we move it to a separate object called **Model**._

Model classes have to extend Framework base `Model` class:

    class MyModel extends \JustCoded\ThemeFramework\Object\Model {}

Framework base `Model` class defines magic `__get()`, `__set()` methods, which allow to have aliases
for methods to be used as properties. 

Let's check an example of whole Model class:

```php
<?php
namespace Boilerplate\Theme\Models;

use JustCoded\WP\Framework\Objects\Model;
use Boilerplate\Theme\Post_Type\Partner;

/**
 * Model to control data of the homepage
 *
 * @property \WP_Query $partners
 */
class Homepage extends Model {
	/**
	 * Get partners query to be used in home views inside the loop
	 *
	 * @return \WP_Query  query object to be used inside the loop
	 */
	public function get_partners() {
		return $this->wp_query( array(
			'post_type'      => Partner::$ID,
			'post_status'    => Partner::STATUS_PUBLISH,
			'order'          => Partner::SORT_DESC,
			'orderby'        => Partner::ORDERBY_DATE,
			'posts_per_page' => 4,
		), __METHOD__ );
	}

}
```

Inside the template we create an object of this class and then can use property alias `$model->partners`
to get access to the created query:

```php
<?php
/* @var \JustCoded\WP\Framework\Web\View $this */

use Boilerplate\Theme\Models\Homepage;

$this->extends( 'layouts/main' );
$model = new Homepage();
?>

// ...

<?php while ( $model->partners->have_posts() ) : $model->partners->the_post(); ?>
	<?php $this->include( 'page/_front-hero' ); ?>
<?php endwhile; ?>

// ...

```

**************************
**Next:** 
[Assets Cache Combine](Assets-Cache-Combine)
