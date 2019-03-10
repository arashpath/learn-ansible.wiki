## Parametrtising Playbook
Ansible had great support for variables. Not only can they be used in playbooks or files, but you can also define them in sixteen different locations!

### [[Directory Structure]]

### [[Variable Priority]]

### Gathering Facts
* We can disable Gathering Facts
```yml
- hosts: all
  gather_facts: false
  tasks:
   - debug: msg="Hello Michael"
```
* We can also Create our own facts.
`/etc/ansible/facts.d/` files present will be avilable in `ansible_local` key
* Fact Catching config in `ansible.cfg`
```ini
[defaults]
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /path/to/cachedir
fact_caching_timeout = 86400
```

### Working with Variables
* [There are over 45 built-in filters in Jinja2](http://jinja.pocoo.org/docs/2.10/templates/#builtin-filters)
* Some core filters are `map`, `replace`, `rejectattr`, `selectattr`, `first`, `last`.
* Example:-
```yml
- hosts: all
  vars:
    users:
      - name: Michael
        department: Engineering
      - name: John
        department: Engineering
      - name: Peter
        department: Finance
  tasks:
    - user: name="{{item.name}}" groups=developers append=yes
      with_items: "{{ users | selectattr('department', 'equalto', 'Engineeting') | list }}"
```
