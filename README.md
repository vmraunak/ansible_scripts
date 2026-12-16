- [Zabbix Agent Installation script](https://github.com/vmraunak/ansible_scripts/blob/main/zabbix_agent_install.yml) : `ansible-playbook -i "<host-ip>," zabbix_agent_install.yml -e "zabbix_server=<ip> zabbix_hostname=<host-name>" -u <user-name> -K`
- [Zabbix Config](https://github.com/vmraunak/ansible_scripts/blob/main/zabbix_conf.yml) : `ansible-playbook -i "<host-ip>," zabbix_conf.yml -e "zabbix_server=<ip> zabbix_hostname=<host-name>" -u <user-name> -K`

- [Docker Installation](https://github.com/vmraunak/ansible_scripts/blob/main/docker_install.yml) : `ansible-playbook -i '<ip>,' docker_install.yml -u <user-name> -K`

- [LVM Creation](https://github.com/vmraunak/ansible_scripts/blob/main/create_lvm.yml) : `ansible-playbook -i "<ip>," create_lvm.yml -e "pvs=sdb vg=LinuxVG lv=LinuxLV dir=/data" -u <user-name> -K`
  - For Ansible posix module : `ansible-galaxy collection install ansible.posix`

- [VM Clock Sync](https://github.com/vmraunak/ansible_scripts/blob/main/vm_clock_sync.yml) : `ansible-playbook -i /path_to_hosts.ini vm_clock_sync.yml -u <user> -K`


