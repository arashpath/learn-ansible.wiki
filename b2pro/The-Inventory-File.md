## Inventory

`ansible all -i /path/to/inventory` -m ping


## Inventory File Options

Option | Explanation 
---------------|-
`ansible_host` | host ip or name
`ansible_user` | ssh user to login 
`ansible_port` | ssh port
`ansible_ssh_private_key_file` | ssh private key
`ansible_ssh_pass` | ssh password for specifed user
`ansible_ssh_common_args` | additional arguments as in `ssh -o`
`ansible_ssh_extra_args`  | same as common args but only used when ssh
`ansible_sftp_extra_args` | same as common args but only used when sftp 
`ansible_scp_extra_args`  | same as common args but only used when scp
`ansible_become_method` | default is `sudo`, but can use `su`, `pbrun`, `pfexec` or `doas` 
`ansible_become_user` | default elevates to `root`  

## Inventory Groups
```ini
[web]
host1.example.com
host1.example.com

[web:vars]
host_var=xyz
```

## Dynamic Inventories
https://docs.ansible.com/ansible/latest/user_guide/intro_dynamic_inventory.html

