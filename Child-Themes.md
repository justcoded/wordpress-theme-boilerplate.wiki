The child theme of the Boilerplate operates on the same principle as the standard Wordpress child theme. The installation process starts installing the starter repository https://github.com/justcoded/wordpress-starter

1. After installing WordPress starter, you should install theme. It's will be parent theme.

composer wp:theme

2. Download child theme.

3. Rename it in the style.css file.
change:
 - Theme Name: Child theme name
 - Description: 
 - Template: parent_theme_name
 - Text Domain: child_textdomain

4. Replace in child theme in Name Spaces first folder to ChildTheme

5. In functions.php child theme change _theme_starter() function, change namespaces	

6. Child theme will include parent theme widgets, css, js


**************************
**Next:** 
[Extending Boilerplate](Extending-Boilerplate)
