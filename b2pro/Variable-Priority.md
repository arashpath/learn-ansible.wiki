## Parametrtising Playbook
Ansible had great support for variables. Not only can they be used in playbooks or files, but you can also define them in sixteen different locations!

Priority | Variable Location | Comments
---------|-------------------|---------
01 | role defaults | `my_role/defaults/main.yml`
02 | inventory file or script group vars |For single host:<br> `192.168.1.1 ansible_user=pr`<br>For group:<br> `[web:vars]` <br> `ansible_user=pr`   
03 | inventory group_vars/all | in `inventory/group_vars/all`
04 | playbook group_vars/all | in ``
05 | inventory group_vars/* |
06 | playbook group_vars/* |
07 | inventory file or script host vars |
08 | inventory host_vars/* |
09 | playbook host_vars/* |
10 | host facts / cached set_facts |
11 | inventory host_vars/* |
12 | playbook host_vars/* |
13 | host facts |
14 | play vars |
15 | play vars_prompt |
16 | play vars_files |
17 | role vars (defined in role/vars/main.yml) |
18 | block vars (only for tasks in block) |
19 | task vars (only for the task) |
20 | include_vars |
21 | set_facts / registered vars |
22 | role (and include_role) params |
23 | include params |
24 | extra vars (always win precedence) | `ansible-playbook -e` 