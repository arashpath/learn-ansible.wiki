## Installing WordPress
Code: [ansible-wordpress](../tree/master/b2pro/ansible-wordpress)

- Installing Dependencies
  - PHP 
    - Install PHP
    - Extentions: php-fpm, php-mysql, php-xml
    - Remove Apache
  - MySQL
    - Install MySQL
    - Remove anonymous users
    - Remove the test database
    - Generate a new root password
    - Output the new root password to screen
  - Nginx
    - Install Nginx
    - Configure Nginx
    - Set Handler to Restart 
  - WordPress
    - Download WordPress
    - Configure WordPress
      - WordPress settings `wp-settings.php`
      - Create MySQL DB and user for WordPress
      - After initial configuration take DB backup `wp_database.sql` 
