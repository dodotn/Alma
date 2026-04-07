Ansible balík pre infra:
- HAProxy: 192.168.10.2
- Web01: 192.168.10.10
- Web02: 192.168.10.20
- DB: 192.168.10.50

Použitie:
1. ansible-galaxy collection install community.mysql
2. ansible-playbook -i inventory.ini site.yml
