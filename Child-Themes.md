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

5. Child theme will inherit parent theme widgets



**************************
**Next:** 
[Extending Boilerplate](Extending-Boilerplate)
