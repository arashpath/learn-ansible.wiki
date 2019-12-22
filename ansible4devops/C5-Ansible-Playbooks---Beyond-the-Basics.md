# Chapter 5 - Ansible Playbooks - Beyond the Basics
## Handlers
- `notify` one of the `handlers` from `tasks`.
    ```yml
    handlers:
      - name: restart apache
        service: name=apache2 state=restarted
    tasks:
      - name: Enable Apache rewrite module.
        apache2_module: name=rewrite stage=present
        notify: restart apache
    ```
- to `notify` multiple `handlers`
    ```yml
    - name: Rebuild application configuration.
      command: /opt/app/rebuild.sh
      notify:
        - restart apache
        - restart memcached
    ```
- to have one one handler notify another
    ```yml
    handlers:
    - name: restart apache
      service: name=apache2 state=restarted
    ```
- Considerations when dealing with handlers:
    - Handlers will only be run if a task notifies the handler.
    - Handlers will run only once, at the end of a play.
      to override use `meta` module 
      ```yml
      - meta: flush_handlers
      ```
    - If the play fails on a particular host (or all hosts) before handlers are 
      notified, the handlers will never be run. to override `--force-handlers`

## Environment variables
- adding lines to the remote user's shell.
  ```yml
  - name: Add an environment variable to the remote user's shell.
    lineinfile: dest=~/.bash_profile regexp=^ENV_VAR= line=ENV_VAT=value
  ```
- use `register` option to store the environment variable in a Ansible variable.
  ```yml
  - name: Add an environment variable to the remote user's shell.
    lineinfile: dest=~/.bash_profile regexp=^ENV_VAR= line=ENV_VAT=value
  - name: Get the value of the environment variable we just added.
    shell: 'source ~/.bash_profile && echo $ENV_VAR'
    register: foo
  - name: Print the value of the environment variable.
    debug: msg="The variable is {{ foo.stdout }}"  
  ``` 
> Environmental Variables may be defined at `.bashrc` & `.profile` also 
  but`.bash_profile` is used in pseudo-TTY thus available to Ansible.
- Globals environment variables are added to `/etc/environment`
  ```yml
  - name: Add a global environment variable.
    lineinfile: dest=/etc/environment regexp=^ENV_VAR= line=ENV_VAR=value
    sudo: yes
  ```
### Per-play environment variables
- For Example
  ```yml
  - name: Download a file, using example-proxy as a proxy.
    get_url: url=http://www.example.com/file.tar.gz dest=~/Downloads/
    environment:
      http_proxy: http://example-proxy:80/
  ```
- passing environment variable via a variable in playbook
  ```yml
  vars:
    var_proxy:
      http_proxy: http://example-proxy:80/
      https_proxy: https://example-proxy:443/
      [etc...]
  tasks:
  - name: Download a file, using example-proxy as a proxy.
    get_url: url=http://www.example.com/file.tar.gz dest=~/Downloads/
    environment: var_proxy
  ```
- For system-wide setup may use following style playbook.
  ```yml
  ---
  # In the 'vars' section of the playbook (set to 'absent' to disable proxy)
  vars:
    proxy_state: present
  # In the 'tasks' section of the playbook:
  tasks:
  - name: Configure the proxy.
    lineinfile:
      dest: /etc/environment
      regexp: "{{ item.regexp }}"
      line: "{{ item.line }}"
      state: "{{ proxy_state }}"
    with_items:
    - { regexp: "^http_proxy=", line: "http_proxy=http://example-proxy:80/"}
    - { regexp: "^https_proxy=", line: "https_proxy=https://example-proxy:443/"}
    - { regexp: "^ftp_proxy=", line: "ftp_proxy=http://example-proxy:80/"}
  ```

## Variables
- Ansible variables begin with letter `[A-Za-z]` and include underscores `_` or
  numbers `[0-9]`
- standard is to use all lowercase and avoid numbers, UPPERCASE or CamelCase
- for inventory file `foo=bar` in a playbook use `foo: bar`
### Playbook Variables
- Variables may be passed via command line
  ```bash
  ansible-playbook example.yml --extra-vars "foo=bar"
  # or --extra-vars "@even_more_vars.json"
  # or --extra-vars "@even_more_vars.yml"
  ```
- Variables can be included with playbook
  ```yml
  ---
  - hosts: localhost
    connection: local
    vars:
      foo: bar
    tasks:
    # Prints "Variable 'foo' is set to bar".
    - debug: msg="Variable 'foo' is set to {{ foo }}"
  ```
- OR from a separate file `vars.yml`
  ```yml
  ---
  - hosts: localhost
    connection: local
    vars_files:
    - vars.yml
    tasks:
    # Prints "Variable 'foo' is set to bar".
    - debug: msg="Variable 'foo' is set to {{ foo }}"
  ```
  ```yml
  ---
  # Variables file 'vars.yml' in the same folder as the playbook.
  foo: bar
  ```
- var files can be imported conditionally
  ```yml
  ---
  - hosts: example
  vars_files:
  - [ "apache_{{ ansible_os_family }}.yml", "apache_default.yml" ]
  tasks:
  - service: name={{ apache }} state=running
  ```
### Inventory variables
- Variables may also be added via Ansible inventory files, either inline with a 
  host definition, or after a group:
  ```ini
  # Host-specific variables (defined inline).
  [washington]
  app1.example.com proxy_state=present
  app2.example.com proxy_state=absent
  # Variables defined for the entire group.
  [washington:vars]
  cdn_host=washington.static.example.com
  api_version=3.0.1
  ```
- Ansible’s documentation recommends **not** storing variables with inventory. 
- Instead, you can use `group_vars` and `host_vars` YAML variable files within 
  a specific path, and Ansible will assign them to individual hosts and groups
  defined in your inventory.
- `/etc/ansible/host_vars/app1.example.com` YAML for host `app1.example.com`.
  ```yml
  ---
  foo: bar
  baz: qux
  ```
- `/etc/ansible/group_vars/web` for entire `web` group.
- We can also put these files (named same way) in `host_vars` or `group_vars` 
  directories in your playbook’s directory. 
- Ansible will use the variables defined in the 
    - inventory  `/etc/ansible/[host|group]_vars` directory first 
    - then it will use variables defined in the playbook directories.
### Registered Variables
- `register` module can be used to store return code, `stderr` or `stdout` in a 
  variable.
### Accessing Variables
- Variables can be used as part of a task using syntax like `{{ variable }}`
- For a list of variables
  ```yml
  ---
  - hosts: localhost
    connection: local
    gather_facts: no
    vars:
      foo:
      - one
      - two
      - three
    tasks:
    - debug: var=foo         # list of item
    - debug: var=foo|first   # first item: convenient filter provided by Jinja2   
    - debug: var=foo[0]      # first item: standard Python array access syntax
  ```
- For larger more structured array using bracket `[]` or dot `.`
  ```yml
  ---
  - hosts: localhost
    connection: local
    tasks:
      - debug: var=ansible_default_ipv4.interface
      - debug: var=ansible_default_ipv4.address
      - debug: var=ansible_{{ ansible_default_ipv4.interface }}
      - debug: var=ansible_eth0.ipv4.address
      - debug: var=ansible_eth0['ipv4']['address']
  ```
### Host and Group variables
```yml
---
- hosts: all
  gather_facts: no
  tasks:
  - name: Check Variables
    debug: var=admin_user
```
- Ansible lets you define / override variables on a per-host or per-group basis
  ```ini
  [group]
  host1 admin_user=jane
  host2 admin_user=jack
  host3
  [group:vars]
  admin_user=john
  ```
#### Automatically-loaded `group_vars` and `host_vars`
> For Variables for all groups `group_vars/all` for all hosts `host_vars/all`
- `group_vars`
  ```yml
  ---
  # File: /etc/ansible/group_vars/group
  admin_user: john
  ```
- `host_vars`
  ```yml
  ---
  # File: /etc/ansible/host_vars/host1
  admin_user: jane
  ```
#### Magic variables with host and group variables and information
> See [Magic Variables](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#accessing-information-about-other-hosts-with-magic-variables)
- `groups`: A list of all group names in the inventory.
- `group_names`: A list of all the groups of which the current host is a part.
- `inventory_hostname`: hostname of the current host, according to inventory 
  (this can differ from `ansible_hostname`, which is system hostname).
- `inventory_hostname_short`: `inventory_hostname` up to the first period.
- `play_hosts`: All hosts on which the current play will be run.
### Facts (Variables derived from system information)
- If you don’t need to use facts set `gather_facts: no` in your playbook
  ```yml
  ---
  - hosts: db
    gather_facts: no
  ```
- If you're using Ansible in tandem with **Puppet** or **Chef** and installed 
  **Facter** or **Ohai** installed on a remote host, Ansible will also include 
  their gathered facts as well, prefixed by `facter_` & `ohai_`, respectively.
- `ansible localhost -m setup` all variable available
#### Local Facts (Facts.d)
- host-specific facts can be defined by placing `.fact` file on the remote hosts
  directory `/etc/ansible/facts.d/`. These files can be either **JSON** or 
  **INI** files, or you could use executable that return JSON. 
- example: 
  - put `/etc/ansible/facts.d/settings.fact` on a remote host.
  ```ini
  [users]
  admin=jane,john
  normal=jim
  ```
  - Run `ansible hostname -m setup -a "filter=ansible_local"` to check.
  - To reload local facts via playbook
  ```yml
  - name: Reload local facts.
    setup: filter=ansible_local
  ```
  - It is better not write playbooks that do not rely on specific details of 
    individual hosts. Local facts may be used in case of executable in facts.d 
    to define the facts based on changing local environments.
  - `setup` module options (like filter) won’t work on remote Windows hosts.   
### Ansible Vault - Keeping secrets secret
- To store sensitive data 
  1. Use a separate secret management service
      - **Vault** by HashiCorp
      - **Keywhiz** by Square
      - AWS’s **Key Management Service** 
      - Microsoft Azure’s **Key Vault**.
  2. Use in build **Ansible Vault**, used to stores encrypted passwords and 
    other sensitive data alongside the rest of your playbook.
- Encripting a Varable File
  ```bash
  ansible-vault encrypt vars.yml    # Encrypting yml file using password
  ansible-vault view vars.yml       # to view the file
  ansible-vault edit vars.yml       # to edit the file
  ansible-vault rekey vars.yml      # to change password
  ansible-vault decrypt vars.yml    # to decrypt the file
  ansible-vault decrypt vars.yml --output -  # View decrypt
  ```
- Running a playbook with encrypted files see [Ansible Vault documentation](https://docs.ansible.com/ansible/latest/user_guide/playbooks_vault.html)
  ```bash
  ansible-playbook playbook.yml --ask-vault-pass
  ansible-playbook playbook.yml --vault-pass-file
  ```
### Variable Precedence
> see [Variable Precedence](https://docs.ansible.com/ansible/latest/user_guide/playbooks_variables.html#variable-precedence-where-should-i-put-a-variable)
- Variable Ranking:
  1. Variables from the command line ( `-e` in the command line) always win.
  2. Connection variables defined in inventory ( `ansible_ssh_user` , etc.).
  3. “Most everything else” (command line switches, variables defined in a play, 
    included variables, role variables, etc.).
  4. Other (non-connection) inventory variables.
  5. Local facts and automatically discovered facts (via `gather_facts` ).
  6. Role default variables (inside a role’s `defaults/main.yml` file).
- Where to define Variables:
  - Roles `defaults` variables will be the fallback in case
    the variable is not defined anywhere else in the chain.
  - Playbooks should rarely define variables (e.g. via `set_fact`) but variables
    should be defined either in included `vars_files` or less often, via 
    **inventory**.
  - Only truly host- or group-specific variables should be defined in 
    **host or group inventories**.
  - Dynamic and static inventory sources should contain a minimum of variables, 
    especially as these variables are often less visible to those maintaining a 
    particular playbook.
  - Command line variables ( `-e` ) should be avoided when possible for sake of 
    maintainability or impotency. 
## If/then/when - Conditionals
### Jinja2 Expressions, Python built-ins, and Logic
- Conditions `when`, `changed_when` and `failed_when`.
- Jinja2 (for templates and conditionals) allows
  - definitions:
    - Strings `"string"`
    - Integers `42`
    - Floats `42.89`
    - Lists `[1, 2, 3]` and Tuples
    - Dictionaries `{key: value, key2: value2}`
    - Booleans `true` and `false`
  - Basic Math operations like addition, subtraction, multiplication and 
    division, and comparisons (`==`for equality, `!=` for inequality, 
    `>=` for greater than or equal to, etc.)
  - Logical operators are `and`, `or`, and `not`.
  - Expressions can be grouped with parenthesis.
  ```python
  # The following expressions evaluate to 'true':
  1 in [1, 2, 3]
  'see' in 'Can you see me?'
  foo != bar
  (1 < 2) and ('a' not in 'best')

  # The following expressions evaluate to 'false':
  4 in [1, 2, 3]
  foo == bar
  (foo != foo) or (a in [1, 2, 3])
  ```
  - tests in Jinja2
    - `foo is defined` to check variable foo is defined or not.
    - `undefined` the opposite of defined
    - `equalto` works like `==`
    - `even` returns `true` if the variable is an even number
    -  `iterable` if you can iterate over the object
- Python built-ins like `string.split`, `[number].is_signed()` to manipulate.
  ```yml
  # Assuming the variable software_version is set to 4.6.1
  - name: Do something only for version 4 of the software.
    [task here]
    when: software_version.split('.')[0] == '4'
  ```
### register
- Can register a output
  ```yml
  - shell: my_command_here
    register: my_command_register
  ```
  Later, you can access (as a string) **stdout** with `my_command_result.stdout`
  and **stderr** with `my_command_result.stderr`.
- Run a playbook with `-v` to inspect a play output. 
  - `changed` whether the play resulted in a change.
  - `delta` the time it took to run the play.
  - `stderr` and `stdout` , etc. 
  - Some modules (like `stat`) add much more data.
### when
- Assume `is_db_server` variable is defined as a boolean (`true` or `false`)
  ```yml
  - yum: name=mysql-server state=present
    when: is_db_server
  ```
- In Case `is_db_server` is only defined in some servers & absent in others.
  ```yml
  - yum: name=mysql-server state=present
    when: (is_db_server is defined) and is_db_server
  ```
- Using `when` in conjunction with variables registered by previous tasks.
  ```yml
  - command: my-app --status
    register: myapp_result
  - command: do-something-to-my-app
    when: "'ready' in myapp_result.stdout"
- Some Real world Examples
  ```yml
  # From our Node.js playbook - register a command's output, then see if the 
  # path to our app is in the output. Start the app if it's not present.
  - command: forever list
    register: forever_list
  - command: forever start /path/to/app/app.js
    when: "forever_list.stdout.find('/path/to/app/app.js') == -1"
  
  # Run 'ping-hosts.sh' script if 'ping_hosts' variable is true.
  - command: /usr/local/bin/ping-hosts.sh
    when: ping_hosts

  # Run 'git-cleanup.sh' script if a branch we're interested in is
  # missing from git's list of branches in our project.
  - command: chdir=/path/to/project git branch
    register: git_branches
  - command: /path/to/project/scripts/git-cleanup.sh
    when: >
      "(is_app_server == true) and 
      ('interesting-branch' not in git_branches.stdout)"

  # Downgrade PHP version if the current version contains '7.0'.
  - shell: php --version
    register: php_version
  - shell: yum -y downgrade php*
    when: "'7.0' in php_version.stdout"

  # Copy a file to the remote server if the hosts file doesn't exist.
  - stat: path=/etc/hosts
    register: hosts_file
  - copy: src=path/to/local/file dest=/path/to/remote/file
    when: hosts_file.stat.exists == false
  ```
### changed_when and failed_when
- `command` or `shell` without `changed_when` will always report a change.
  ```yml
  - name: Install dependencies via Composer.
    command: >
      "/usr/local/bin/composer global require phpunit/phpunit --prefer-dist"
    register: composer
    changed_when: "'Nothing to install or update' not in composer.stdout"
  ```
- using `failed_when`
  ```yml
  - name: Import a Jenkins job via CLI.
    shell: >
      java -jar /opt/jenkins-cli.jar -s http://localhost:8080/
      create-job "My Job" < /usr/local/my-job.xml
    register: import
    failed_when: "import.stderr and 'already exists' not in import.stderr"
    # Ansible to report a failure when the command returns an error, 
    # and that error doesn’t contain ‘already exists’.
  ```
### ignore_errors
- Sometimes errors don’t actually indicate a problem, but playbooks to stop 
  executing. `ignore_errors: true` can be added to these task.
## Delegation, Local Actions, and Pauses
- To run the task on another host besides the one(s) being managed by the 
  playbook use `delegate_to`
  ```yml
  - name: Add server to Munin monitoring configuration.
    command: monitor-server webservers {{ inventory_hostname }}
    delegate_to: "{{ monitoring_master }}"
  ```
- In case of delegating to localhost
  ```yml
  - name: Remove server from load balancer.
    command: remove-from-lb {{ inventory_hostname }}
    delegate_to: 127.0.0.1
  # OR
  - name: Remove server from load balancer.
    local_action: command remove-from-lb {{ inventory_hostname }}
  ```
### Pausing playbook execution with wait_for
- Using `local_action` to wait for freshly booted server.
  ```yml
  - name: Wait for webserver to start.
    local_action:
      module: wait_for
      host: "{{ inventory_hostname }}"
      port: "{{ webserver_port }}"
      delay: 10       # 10 seconds before the first check and between checks.
      timeout: 300    # 5-minute timeout 
      state: started
  ```
- `wait_for` can be used to pause your playbook execution to wait for:
  - Using `host` and `port`, wait a maximum of timeout seconds for the port to 
    be available (or not).
  - Using  `path` (and `search_regex` if desired), wait a maximum of timeout 
    seconds for the file to be present (or absent).
  - Using `host` and `port` and `drained` for the `state` parameter, check if a 
    given port has drained all it’s active connections.
  - Using `delay`, you can simply pause playbook execution for a given amount 
    of time (in seconds).
### Running an entire playbook locally
- Running playbook locally `ansible-playbook test.yml --connection=local`
  ```yml
  ---
  - hosts: 127.0.0.1
    gather_facts: no
    tasks:
    - name: Check the current system date.
      command: date
      register: date
    - name: Print the current system date.
      debug: var=date.stdout
  ```
## Prompts
> see [Prompts](https://docs.ansible.com/ansible/latest/user_guide/playbooks_prompts.html#prompts)
- To prompt user for value of a variable use `vars_prompt` before running tasks.
  - `private`: Default is `yes` input will be hidden on the command line.
  - `default`: You can set a default value for the prompt.
  - `encrypt` / `confirm` / `salt_size`: These values can be set for passwords 
    so you can verify the entry (the user will have to enter the password twice 
    if `confirm` is set to `yes` ), and `encrypt` it using a salt (with the 
    specified size and crypt scheme). 
  ```yml
  ---
  - hosts: all
    vars_prompt:
    - name: share_user
      prompt: "What is your network username?"
      private: no
    - name: share_pass
      prompt: "What is your network password?"
      private: yes  # Default is yes
  ```
## Tags
> Tags allow you to run (or exclude) subsets of a playbook’s tasks. 
- You can tag roles, included files, individual tasks, and even entire plays.
  ```yml
  # Single Tag
  tags: one
  # Shorthand list syntax.
  tags: ['one', 'two', 'three']
  # Explicit list syntax.
  tags:
    - one
    - two
    - three
  ```
- examples:
    - `ansible-playbook tags.yml --tags "tomcat,say"` or
    - `ansible-playbook tags.yml --skip-tags "notifications"` 
  ```yml
  ---
  # You can apply tags to an entire play.
  - hosts: webservers
    tags: deploy

    roles:
      # Tags applied to a role will be applied to the tasks in the role.
      - { role: tomcat, tags: ['tomcat', 'app'] }

    tasks:
      - name: Notify on completion.
        local_action:
        module: osx_say
        msg: "{{inventory_hostname}} is finished!"
        voice: Zarvox
        tags:
          - notifications
          - say

      - include: foo.yml
        tags: foo
  ```
## Blocks
> Blocks allow you to group related tasks together and apply particular task 
  parameters on the block level. They also allow you to handle errors inside 
  the blocks.

- Using blocks to run group of tasks with `with_items`, `when`, or `sudo`. 
  ```yml
  ---
  - hosts: web
    tasks:
    # Install and configure Apache on RedHat/CentOS hosts.
    - block:
      - yum: name=httpd state=present
      - template: src=httpd.conf.j2 dest=/etc/httpd/conf/httpd.conf
      - service: name=httpd state=started enabled=yes
    when: ansible_os_family == 'RedHat'
    sudo: yes
    # Install and configure Apache on Debian/Ubuntu hosts.
    - block:
      - apt: name=apache2 state=present
      - template: src=httpd.conf.j2 dest=/etc/apache2/apache2.conf
      - service: name=apache2 state=started enabled=yes
    when: ansible_os_family == 'Debian'
    sudo: yes
  ```
- Use block to gracefully handle task failures (`block`, `rescue` and `always`)
  ```yml
  tasks:
    - block:
      - name: Shell script to connect the app to a monitoring service.
        script: monitoring-connect.sh
    rescue:
      - name: This will only run in case of an error in the block.
        debug: msg="There was an error in the block."
    always:
      - name: This will always run, no matter what.
        debug: msg="This always executes."
  ```
## Summary