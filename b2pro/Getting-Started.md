## Working On 
### Windows Desktop Setup
* Windows 10 with VirtualBox, Vagrant, VisualCode ,ansible inside WSL - Ubuntu 

### Linux Server Setup
* ArchLinux with `pacman -Sy virtualbox vagrant ansible tmux vim`

## Creating Your Env
### Creating VM using vagrant
```bash
mkdir ansible-book && cd ansible-book
vagrant init ubuntu/trusty64
vagrant up
```
### Ansible Provisioning
```ru
config.vm.provision "ansible" do |ansible|  #use "ansible_local" on Windows
  ansible.playbook = "provisioning/playbook.yml"
end
```

-----
- Ansible Docs : http://docs.ansible.com/ansible/index.html
- Ansible examples: https://github.com/ansible/ansible-examples