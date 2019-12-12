# Chapter 1 - Getting Started with Ansible
## Ansible and Infrastructure Management
### On snowflakes and shell scripts
- Snowflake Servers: servers that are uniquely configured and impossible to recreate from scratch because they were hand-configured without documentation.
### Configuration management
- CFEngine, Puppet, Chef are present but do not provide simplicity of shell & command-line configuration.
- Ansible: helps to manage servers exactly the same as they have in the past, but in a repeatable and centrally managed way.
## Installing Ansible
- On mac python2.7: `sudo pip install ansible`.
- Ansible directly within Windows is unsupported and prone to breaking.
- for RHEL-family: `yum -y install ansible`
- for Debian-family:
    ```bash
    sudo apt-add-repository -y ppa:ansible/ansible
    sudo apt-get update
    sudo apt-get install -y ansible 
    ```
## Creating a basic inventory file
- Inventory files default location: `/etc/ansible/hosts`
    ```ini
    [example]
    www.example.com
    ```
## Running your first Ad-Hoc Ansible command
- ansible 
- ansible example -a "free -m" -u [username]
## Summary