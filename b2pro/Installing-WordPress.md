## Installing WordPress
Code: [ansible-wordpress](../tree/master/b2pro/ansible-wordpress)

### Installing PHP
  - Install PHP
  - Extentions: php-fpm, php-mysql, php-xml
  - Remove Apache

### Installing MySQL
  - Install MySQL
  - Remove anonymous users
  - Remove the test database
  - Generate a new root password
  - Create `/root/.my.cnf`

### Nginx
- Install Nginx
- Configure Nginx
  - Add fpm in upstream block
    `cat /etc/php/7.0/fpm/pool.d/www.conf | grep "listen ="`
  - Add `index.php` and test
    ```bash
    sudo mkdir –p /var/www/book.example.com
    echo "<?php echo date('H:i:s'); " \
      | sudo tee /var/www/book.example.com/index.php
    ```
- Set Handler to Restart Nginx

### WordPress
- Download WordPress
  ```bash
  mkdir -p provisioning/files
  curl https://wordpress.org/latest.zip > provisioning/files/wordpress.zip
  ```
- Configure WordPress
  - Create MySQL DB and user for WordPress
  - Create `wp-settings.php` by configuring WordPress initially.
  - After initial install take DB backup `wp_database.sql`.
  - Check if WordPress db exist and Restore Database only if it doesn't exists.
  - make Playbook idempotent
    ```yml
    - name: Example changed_when
      command: ls /tmp
      register: demo
      changed_when: '"wordpress" in demo.stdout'
    ```