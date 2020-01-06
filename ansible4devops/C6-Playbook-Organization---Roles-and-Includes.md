# Chapter 6 - Playbook Organization - Roles and Includes
## Includes
> Prior to Ansible 2.4, only `include` was available and it behaved differently 
  depending on context.

|import*|include*|
|------|-------|
| - `import_playbook`|-`include`|
| - `import_tasks`| -`include_tasks`|
| - `import_roles`| - `include_roles`|
||- `include_vars`|
|pre-processed when parsed | processed as encountered on execution |
|static|dynamic|
### Dynamic includes
- use `include*` from dynamic includes.
  ```yml
  # Always Works
  - include_tasks: "{{ some_tasks }}_playbook.yml"
    when: some_tasks is defined

  # Fails if "some_tasks" is not defined in vars/vars_files or passed on run.
  # Static imports cannot use variables from facts or inventory
  - import_tasks: "{{ test_tasks }}_playbook.yml"
    when: test_tasks is defined
  ``` 
### Handler includes
```yml
handlers:
  - include: included-handlers.yml
```
### Playbook includes
```yml
- hosts: all
  tasks:
    [...]
  - include: web.yml
  - import_playbook: web.yml
```
### Complete includes example
> see [drupal-includes](../blob/master/ansible4devops/drupal-includes/provisioning/playbook.yml)
## Roles
### Role scaffolding
### Building your first role
### More flexibility with role vars and defaults
### Other role parts: handlers, files, and templates
#### Handlers
#### Files and Templates
### Organizing more complex and cross-platform roles
## Ansible Galaxy
### Getting roles from Galaxy
#### Using role requirements files to manage dependencies
### A LAMP server in eight lines of YAML
### A Solr server in eight lines of YAML
### Helpful Galaxy commands
### Contributing to Ansible Galaxy
## Summary