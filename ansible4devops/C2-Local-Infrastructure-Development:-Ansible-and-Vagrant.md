# Chapter 2 - Local Infrastructure Development: Ansible and Vagrant
## Prototyping and testing with local virtual machines
- best practices dictate that infrastructure (which is becoming more and more important to the software that runs on it) should be thoroughly tested as well.
## Your first local server: Setting up Vagrant
- Install Vagrant & VirtualBox
  ```bash
  vagrant box add geerlingguy/centos7
  vagrant init geerlingguy/centos7
  # To Start
  vagrant up
  # To Stop 
  vagrant halt
  vagrant destroy
  ```
## Using Ansible with Vagrant
- Vagrant provisioning for ansible
  ```ruby
  # Provisioning configuration for Ansible.
  config.vm.provision "ansible" do |ansible|
  ansible.playbook = "playbook.yml"
  end
  ```
## Your first Ansible playbook
- Testing ansible with vagrant
  ```yml
  ---
  - hosts: all
    sudo: yes
    tasks:
    - name: Ensure NTP (for time synchronization) is installed.
      yum: name=ntp state=present
    - name: Ensure NTP is running.
      service: name=ntpd state=started enabled=yes
  ```
## Summary