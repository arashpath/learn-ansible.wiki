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
    lineinfile: dest=~/.bash_profile regexp=^ENV_VAR= line=ENV_VAT=valu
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
    individual hosts. Local facts may be used in case of executables in facts.d 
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
- Running a playbook with encripted files see [Ansible Vault documentation](https://docs.ansible.com/ansible/latest/user_guide/playbooks_vault.html)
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
  - Playbooks should rarely define variables (e.g. via 
    `set_fact`) but variables should be defined either in included `vars_files` or less often, via **inventory**.
  - Only truly host- or group-specific variables should be
    defined in **host or group inventories**.
  - Dynamic and static inventory sources should contain a 
    minimum of variables, especially as these variables are 
    often less visible to those maintaining a particular
    playbook.
  - Command line variables ( `-e` ) should be avoided when 
    possible for sake of maintainability or idempotence. 
## If/then/when - Conditionals
### Jinja2 Expressions, Python built-ins, and Logic
### register
### when
### changed_when and failed_when
### ignore_errors

## Delegation, Local Actions, and Pauses
### Pausing playbook execution with wait_for
### Running an entire playbook locally

## Prompts
## Tags
## Blocks
## Summary