# Theme Boilerplate with a modern code structure

Theme Boilerplate is a [WordPress](https://wordpress.org/) starter theme, which can be used for custom theme rapid development start. 
It's highly recommended for big projects (several unique templates, long-scroll landing pages, Custom Post Types and custom queries).

Theme core files (base classes) are presented as separate wordpress plugin package 
called [WordPress Theme Framework](https://github.com/justcoded/wordpress-theme-framework). They were
moved as a plugin to provide easier support and updates population through different site installations.

This solution makes possible to deliver new updates and hot fixes without modifying the theme code.

## Better file structure

The organization of a theme is very similar to modern PHP Frameworks. We totally separated registration of hooks and components, query logic, and the templates.

We tried to keep as much standard WordPress features as possible, so all "views" work in the same Template
Hierarchy as standard templates, just grouped by content types (with folders).

![File structure](assets/boilerplate-file-structure.png)


## Object-oriented. Code autoload

Main code is written with classes, using best practices of inheritance and incapsulation. 
Autoload technique helps to load only classes we need for particular page (faster loading).

Folders structure helps to quickly find the small peace of code you need to write or update.

## Improved Templates Structure

All templates are now grouped by post type (like `page` or `post`) or by section (like `search`, `widgets`). 
When you develop a big site with lot of custom templates it's extremely useful to find the correct template.

Furthermore, folders grouping does not break standard WordPress [Template Hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/). 
You can use all the same template names as you usually do. Just place them in a post-type-related folder! 

## Template Inheritance

We added modern template inheritance system based on layouts (very similar to Laravel and Yii frameworks). 
Some WordPress developers call it a "Theme Wrapper". Markup is handled by one layout file 
(or more if needed) instead of being scattered across all template files as in typical themes.
Stay <abbr title="Don't repeat yourself">DRY</abbr>!

## Security and optimizations

Theme files are nice and clean, and Theme Framework has a lot of hooks to make your WordPress more secure and keep the final generated HTML clean and optimized.

## Boilerplate-based theme generator

As a part of [WordPress Starter](https://github.com/justcoded/wordpress-starter) we have custom composer commands, which generates a theme with a custom name, namespace and textdomain.

**************************
**Next:** 
[Installation](Installation)