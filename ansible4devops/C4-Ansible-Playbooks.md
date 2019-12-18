# Chapter 4 - Ansible Playbooks
## Power plays
> In Ansible, you write playbooks (a list of instructions describing the steps 
  to bring your server to a certain configuration state) that are then played 
  on your servers.
- Written in YAML
- Shell Script to Install Apache `./shell-script.sh`
  ```bash
  #!/bin/bash
  # Install Apache.
  yum install --quiet -y httpd httpd-devel
  # Copy configuration files.
  cp /path/to/config/httpd.conf /etc/httpd/conf/httpd.conf
  cp /path/to/config/httpd-vhosts.conf /etc/httpd/conf/httpd-vhosts.conf
  # Start Apache and configure it to run at boot.
  service httpd start
  chkconfig httpd on
  ```
- Ansible Playbook `ansible-playbook cmd-playbook.yml`
  ```yml
  - hosts: all
    tasks:
      - name: Install Apache
        command: yum install --quiet -y httpd httpd-devel
      - name: Copy configuration files
        command: >
          cp /path/to/config/httpd.conf /etc/httpd/conf/httpd.conf
      - command: >
          cp /path/to/config/httpd-vhosts.conf /etc/httpd/conf/httpd-vhosts.conf
      - name: Start Apache and confugure it to run at boot
        command: service httpd start
      - command: chkconfig httpd on
  ```
- Ansible Playbook - Now with idempotence!
  ```yml
  ---
  - hosts: all
    tasks:
    - name: Install Apache.
      yum: name={{ item }} state=present
      with_items:
      - httpd
      - httpd-devel
    - name: Copy configuration files.
      copy:
        src: "{{ item.src }}"
        dest: "{{ item.dest }}"
        owner: root
        group: root
        mode: 0644
      with_items:
      - {
          src: "/path/to/config/httpd.conf",
          dest: "/etc/httpd/conf/httpd.conf"
      }
      - {
          src: "/path/to/config/httpd-vhosts.conf",
          dest: "/etc/httpd/conf/httpd-vhosts.conf"
      }
    - name: Make sure Apache is started and configure it to run at boot.
      service: name=httpd state=started enabled=yes
  ```
1. `---` is to mark this document as using YAML syntax.
2. `- hosts: all` defines **a play**, and tells Ansible to run the play on 
  **all hosts** that it knows about.
3. `sudo: yes` to run all the commands through sudo
4. `tasks:` tells Ansible that what follows is a list of tasks to run.
5. The first task `name: Install Apache..` human-readable description to the 
    play that follows.
    - Using `yum` module, Ansible will take the items array we pass and make 
    sure the packages we define are:
      - `state=present` installed. 
      - `state=latest` to ensure the latest version is installed. 
      - `state=absent` to make sure the package is not installed.
    - Ansible allows simple lists to be passed into tasks using `with_items:` 
    each line will be passed into the play, one by one. each of the items will 
    be substituted for the `{{ item }}` variable.
6. The second task again starts with a human-readable name (which could be left 
    out if you’d like).
    - `copy` module to copy files from a source (on our local workstation) to a
    destination (the server being managed).
    - For an array with multiple elements for variable substitution; use syntax 
    `{var1: value, var2: value}`. It can have as many variables as you want 
    within, or even nested levels of variables. 
    - Use a dot to access the variable within the item `{{ item.var1 }}`.
7. The third task also uses a name to describe it in a human-readable format.
    - `service` module to describe the desired state of a particular service. 
    i.e. `httpd` `state=started` to run at system startup, `enabled=yes`.
## Running Playbooks with ansible-playbook
### Limiting playbooks to particular hosts and groups
```bash
ansible-playbook playbook.yml --limit app        # limit to a group of servers
ansible-playbook playbook.yml --limit app1       # limit to a particular server
ansible-playbook playbook.yml --list-hosts       # list of host to be affected 
```
### Setting user and sudo options with ansible-playbook
> sudo deprecated using become `ansible-doc -t become -l`
- connection `user` if defined in playbook alongside `host` can be 
  override using `--user (-u)`. 
- if not `user` defined in inventory file for particular host.
  3. local user account name. 
- Other options for passing sudo password to remote server
    - `--ask-become-pass (-K)` sudo password
    - `--become (-b)` explicitly force all tasks to use sudo.
    - `--become-user (-U)` to specify sudo user.
    - `--ask-pass(-k)` to specify password for ansible user.
```bash
ansible-playbook playbook.yml --remote-user=johndoe
ansible-playbook --sudo --sudo-user=janedoe --ask-sudo-pass
```
### Other options for ansible-playbook
- `--inventory=PATH (-i PATH)`: custom inventory file (default 
  `/etc/ansible/hosts`).
- `--verbose (-v)`: Verbose mode, `-vvvv` to give every minute detail.
- `--extra-vars=VARS (-e VARS`): Define variables to be used in the playbook,
  in `"key=value,key=value"` format.
- `--forks=NUM (-f NUM)`: Number for forks (integer). Set this to a number
  higher than 5 to increase the number of servers on which Ansible will run 
  tasks concurrently.
- `--connection=TYPE (-c TYPE)`: connection type to be used (this defaults to
  ssh; use local to run a playbook on your local machine, or on a remote server
  via cron).
- `--check`: Run the playbook in Check Mode (‘Dry Run’); all tasks defined in 
  the playbook will be checked against all hosts, but none will actually be run.
## Real-world playbook: CentOS Node.js app server
> see [node-playbook](../blob/master/ansible4devops/node-playbook/provisioning/playbook.yml)
### Add extra repositories
### Deploy a Node.js app
  - `copy` module works very well for single or small groups of files, and 
    recurses through directories automatically.
  - `synchronize` module for copying deeply-nested directory structures.
  - `unarchive` module may be used for copying an archive and expanding in place
    on the server. 
### Launch a Node.js app
### Node.js app server summary
## Real-world playbook: Ubuntu LAMP server with Drupal
> see [drupal-playbook](../blob/master/ansible4devops/drupal-playbook/provisioning/playbook.yml)
### Include a variables file, and discover pre_tasks and handlers
- Using one or more included variable files cleans up your main playbook file, 
  and lets you organize all your configurable variables in one place.
- Ansible lets you run tasks before or after the main set of tasks using 
  `pre_tasks` and `post_tasks`.
- `handlers` are special kinds of tasks you run at the end of a group of tasks 
  by adding the `notify` option to any of the tasks in that group. The handler 
  will only be called if one of the tasks notifying the handler makes a change 
  to the server (and doesn’t fail), and it will only be notified at the end of
  the group of tasks.
### Basic LAMP server setup
### Configure Apache
### Configure PHP with lineinfile
- Ansible’s lineinfile module does a simple task: ensures that a particular 
  line of text exists (or doesn’t exist) in a file.
### Configure MySQL
- Ansible works with many databases out of the box (MongoDB, MySQL, PostgreSQL, 
  Redis and Riak)
- Ansible uses the MySQLdb Python package (python-mysqldb) to manage a 
  connection to the database server, and assumes the default root account 
  credentials.
- you can add a `.my.cnf` file to your remote user’s home directory containing 
  the database credentials to allow Ansible to connect to the MySQL database 
  without leaving passwords in your Ansible playbooks or variable files.
### Install Composer and Drush
> Drush is command-line companion of Drupal
- `command` vs `shell`
  - `command` module is the preferred option for running commands on a host 
    (when an Ansible module won’t suffice), and it works in most scenarios.
  - `command` doesn’t run the command via the remote shell `/bin/sh`, so options
    like `<`, `>`, `|`, and `&`, and local environment variables like `$HOME` 
    won’t work.
  - `shell` allows you to pipe command output to other commands, access the 
    local environment, etc.
  - `script` executes shell scripts (though it’s almost always a better idea to
    convert shell scripts into idempotent Ansible playbooks!)
  - `raw` executes raw commands via SSH (it should only be used in circumstances
    where you can’t use one of the other options)
### Install Drupal with Git and Drush
### Drupal LAMP server summary
## Real-world playbook: Ubuntu Apache Tomcat server with Solr
> see [solr-playbook](../blob/master/ansible4devops/solr-playbook/provisioning/playbook.yml)
### Include a variables file, and more pre_tasks and handlers
### Install Apache Tomcat
### Install Apache Solr
### Apache Solr server summary
## Summary
