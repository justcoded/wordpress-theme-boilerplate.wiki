While main code base is object-oriented, we still need simple functions for trivial things. 
This functionality is placed inside `inc` folder. By default we have 3 files inside:

- `helpers.php`
- `hooks.php`
- `template-funcs.php`

### Helpers

Helpers are simple functions, which perform some simple data processing. This can be some data formatters,
format adapters or similar.

_Example: we have product catalog on our site (no e-commerce) and we need have a lot of product banners
over the site. Each banner print price along all other information and you want to be sure it has the 
same format like "{currency} {amount with 2 digits}". You can create simple helper function `{prefix}_price()`, 
and use it inside the templates_ 

### Hooks

Major of hooks are registered inside the `app`. However there are some hooks, which are not important or
has very generic definition. We place such hooks inside this file.

_Example: Body class adjustment based on some logic._

_Example: Excerpt length hook._

### Template functions

The main part of the Wordpress templates is [The Loop](https://codex.wordpress.org/The_Loop). Functions,
which generates some content for post/pages or custom post types are added here.

_Example: `{prefix}_posted_on()` printed formatted post date_
 
**Available functions by default:**

| Function | Description |
| -------- |  ----------- |
| {prefix}_posted_on() | Print formatted post date and post author |
| {prefix}_entry_footer() | Print formatted post categories, tags and other meta info |



**************************
**Next:** 
[Post Types and Taxonomies](Post-Types-and-Taxonomies)
