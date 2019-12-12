
# Chapter 3 - Ad-Hoc Commands
## Conducting an orchestra
## Build infrastructure with Vagrant for testing
## Inventory file for multiple servers
## Your first ad-hoc commands
### Discover Ansible’s parallel nature
```bash
ansible multi -a "hostname"         # Check Host Name
ansible multi -a "hostname" -f 1    # Single fork i.e one server at a time
``` 
### Learning about your environment
```bash
ansible multi -a "df -h"            # disk Usage
ansible multi -a "free -m"          # Free Memory
ansible multi -a "date"             # Date
```
### Make changes using Ansible modules
```bash
#ansible multi -a "ln -sf /usr/share/zoneinfo/Asia/Kolkata /etc/localtime"
#ansible multi --become -m shell -a  "echo \"nameserver 8.8.8.8\" >> /etc/resolv.conf"
ansible multi --become -m yum -a "name=ntp state=present"
ansible multi --become -m service -a "name=ntpd state=started enabled=yes"
ansible multi --become -a "service ntpd stop"
ansible multi --become -a "ntpdate -q 0.rhel.pool.ntp.org"
ansible multi --become -a "service ntpd start"
```
## Configure groups of servers, or individual servers
### Configure the Application servers
```bash
ansible app --become -m yum -a "name=MySQL-python state=present"
ansible app --become -m yum -a "name=python-setuptools state=present"
ansible app --become -m easy_install -a "name=django<2"
#ansible app -a "python -c 'import django; print django.get_version()'"
```
### Configure the Database servers
```bash
ansible db -b -m yum -a "name=mariadb-server state=present"
ansible db -b -m service -a "name=mariadb state=started enabled=yes"
ansible db -b -a "iptables -F"
ansible db -b -a "iptables -A INPUT -s 192.168.60.0/24 -p tcp \
    -m tcp --dport 3306 -j ACCEPT"
ansible db -b -m yum -a "name=MySQL-python state=present"
ansible db -b -m mysql_user -a "name=django host=% password=12345 \
    priv=*.*:ALL state=present"
```
### Make changes to just one server
```bash
ansible app -b -a "service ntpd status"
ansible app -b -a "service ntpd restart" --limit "192.168.60.4"
ansible app -b -a "service ntpd restart" --limit "*.4"         #Simple Wildcard
ansible app -b -a "service ntpd restart" --limit ~".*\.4"      #regex `~`
```
## Manage users and groups
```bash
ansible app -b -m group -a "name=admin state=present"
ansible app -b -m user  -a "name=johndoe group=admin createhome=yes"
# generate_ssh_key=yes, uid=[uid], shell=[shell], password=[encrypted-password]
ansible app -b -m user -a "name=johndoe state=absent remove=yes"
```
## Manage files and directories
### Get information about a file
```bash
ansible multi -m stat -a "path=/etc/environment"
```
### Copy a file to the servers
```bash
ansible multi -m copy -a "src=/etc/hosts dest=/tmp/hosts"
```
### Retrieve a file from the servers
```bash
ansible multi --become -m fetch -a "src=/etc/hosts dest=/tmp"
```
### Create directories and files
```bash
ansible multi     -m file -a "dest=/tmp/test mode=644 state=directory"
ansible multi -b  -m file -a "src=/tmp/test dest=/tmp/test2 \
    owner=root group=root state=link"
```
### Delete directories and files
```bash
ansible multi -b -m file -a "dest=/tmp/test state=absent"
```
## Run operations in the background
- `-B <sec>`: max sec to let job run.
- `-P <sec>`: wait b/w polling the servers for job update.
### Update servers asynchronously, monitoring progress
```bash
ansible multi -b -B 3600      -a "yum -y update"  # Default poll(-P) is 10 sec.
```
### Fire-and-forget tasks
```bash
ansible multi -b -B 3600 -P 0 -a "yum -y update"  # poll<0 for non blocking
ansible multi -b -m async_status -a "jid=489616010458.13091"     # Check status
```
## Check log files
```bash
ansible multi -b -a "tail /var/log/messages"
ansible multi -b -m shell -a "tail /var/log/messages | \
    grep ansible-command | wc -l"
```
## Manage cron jobs
> Custom Cron files inside `/etc/cron.d/` 
  may be specified with `cron_file=FileName` 
```bash
ansible multi -b -m cron -a "name='daily-cron-all-servers' \
    hour=4 job='/path/to/daily-script.sh'"
ansible multi -b -a 'crontab -l'
ansible multi -b -m cron -a "name='daily-cron-all-servers' state=absent"
```
## Deploy a version-controlled application
> use `accept_hostkey=yes` to by pass 'unknown hostkey' error
```bash
ansible app -b -m package -a "name=git state=present"
ansible app -b -m git -a "repo=git://example.com/path/to/repo.git \
    dest=/opt/myapp update=yes version=1.2.4"
# Example
ansible app -b -m git -a "repo=https://github.com/paunin/PostDock.git \
    dest=/opt/myapp update=yes version=1.4"
ansible app -b -a "ls -la /opt/myapp"
ansible app -b -m git -a "repo=https://github.com/paunin/PostDock.git \
    dest=/opt/myapp update=yes version=1.5"
```
## Ansible’s SSH connection history
> Ansible uses the connection to transfer one or a few files defining a play or
  command to teh remote server, then runs the play/command, then deletes the 
  transferred file(s), and reports back the results.
### Paramiko
> Initially, Ansible used permiko - an open source SSH2 implementation for 
  python exclusively.
- permiko is default in systems (like RHEL 5/6) which don't support ControlPersist i.e. OpenSSH < 5.6 
### OpenSSH (default)
> Ansible 1.3 onwards uses native OpenSSH
### Accelerated Mode
> Can Offer 2-4 times faster performance specially for file transfers 
- Connects via SSH `22` and further commands and transfers via `5099` port
- Requires `python-keyczar` package. 
- For using sudo must disable requiretty and sudo password in sudoer file
    - `Defaults: username !requiretty` 
    - `NOPASSWD`
- Enabled in playbook as follows
```yml
---
- hosts: all
  accelerate: true
  accelerate_port: #default is 5099
```
### Faster OpenSSH in Ansible 1.5+
> Will send and execute commands for most Ansible modules directly over the SSH,  
  instead of copying files, running them on the remote server and then removing 
  them.
- enabled by adding `pipelining=True` under the `[ssh_connection]` section of
  Ansible configuration file `ansible.cfg`.
- Must also comment `Defaults requiretty` option in `/etc/sudoers`
- OpenSSH >= 5.6 required on host running `ansible` and `ansible-playbook` 
## Summary
