# Chapter 6 - Playbook Organization - Roles and Includes
## Includes
> Prior to Ansible 2.4, only `include` was available and it behaved differently 
  depending on context.
- All `import*` statements are pre-processed at the time playbooks are parsed.
- All `include*` statements are processed as they are encountered during the 
  execution of the playbook.
### Dynamic includes
### Handler includes
### Playbook includes
### Complete includes example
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