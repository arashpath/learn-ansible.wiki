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
### Add extra repositories
### Deploy a Node.js app
### Launch a Node.js app
### Node.js app server summary
## Real-world playbook: Ubuntu LAMP server with Drupal
### Include a variables file, and discover pre_tasks and handlers
### Basic LAMP server setup
### Configure Apache
### Configure PHP with lineinfile
### Configure MySQL
### Install Composer and Drush
### Install Drupal with Git and Drush
### Drupal LAMP server summary
## Real-world playbook: Ubuntu Apache Tomcat server with Solr
### Include a variables file, and more pre_tasks and handlers
### Install Apache Tomcat
### Install Apache Solr
### Apache Solr server summary
## Summary
