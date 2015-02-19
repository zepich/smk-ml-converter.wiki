# IMPORTANT
PLEASE DO NOT execute the converter on a live database or WordPress instance! Please test everything before you use the data as a live website! 

# DISCLAIMER
We can not guarantee that this software works as you expect it!

## 1. Requirements
* php-cli
* MySQL Server, MySQL Client and php-mysql
* Composer
* Terminal

## 2. Installation
1. Checkout the GIT repository to a directory
2. Run `composer install`
3. (Copy and) Edit the configuration file for the converter (config.ini). Please change only the important values!

## 3. Usage modes
The converter has three modes:
* `prepare`: Prepares the SMK database to use the database with a normal WordPress instance
* `reset`: Resets the password for the admin user after you configured WordPress correctly
* `convert`: Converts each post and term to a multilanguage term with polylang

## 4. Command line arguments
* -c [configfile]:   Provides the name of the configuration file
* -d:                Dry mode, executes no changes on the database but works trough all the steps

## 5. Complete HowTo
This is a complete tutorial to convert your SMK database to a normal WordPress database. Please create a MySQL backup after every converter command.

1. Install the converter
2. Configure the converter with the configuration file. You can have multiple configuration files in the directory.
3. Execute the converter command: `php converter.php -c config.ini prepare` (_Please replace 'config.ini' with the name of your configuration file._)
4. Download and install WordPress in a directory where you like it. The directory should be accessible within a browser.
5. Configure the WordPress configuration file manually. Copy wp-config-sample.php and name it wp-config.php. Enter all database parameters and create the security strings.
6. Execute the converter command: `php converter.php -c config.ini reset` (_Please replace 'config.ini' with the name of your configuration file._)
7. Use a browser to open the administration login of your WordPress instance
8. Login to the WordPress control panel with the login data provided by the converter
9. Download the plugin **Polylang** from the WordPress plugin repository and add it to your `plugins` directory. (_We recommend you to do this step manually and not with the WordPress plugin installer._)
10. Activate the plugin in the WordPress plugin management.
11. Configure the plugin. Add all available languages and define the default languages. **If you don't do this step correct, the convert can't assign the posts and terms to the correct language!**
12. Execute the converter command: `php converter.php -c config.ini convert` (_Please replace 'config.ini' with the name of your configuration file._)
13. Please edit a term and save it without any changes. WordPress needs this step to display the category tree correctly (see 6. Known problems)

## 6. Known problems
* The converter will generate each category for each language. WordPress has something like a parent-children cache and we can't clear them. After the converter has converted everything and you check the list of categories, the parent-children will not be displayed correctly. To fix this you have to edit a category and save it. If you have a solution for this problem please send us a mail!