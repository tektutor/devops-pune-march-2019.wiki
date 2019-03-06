# Frequently used Ansible commands

**Installing Ansible in Ubuntu 16.04 or later (64-bit OS) **
1. sudo apt-get update
1. sudo apt-get install software-properties-common
1. sudo apt-add-repository --yes --update ppa:ansible/ansible
1. sudo apt-get install ansible

**Installing Ansible in CentOS 7.4+ (64-bit OS)**
1. sudo yum install -y epel-release
1. sudo yum install -y ansible

**Checking Ansible version**<br>
ansible --version

**Building a custom Docker Ubuntu image with with necessary Ansible pre-requisities**

You need admin privileges to build a docker image, hence make sure you are performing the below as a root or sudo.

1. git clone https://github.com/tektutor/ansible-ubuntu.git
1. cd ansible-ubuntu
1. ssh-keygen
1. cp ~/.ssh/id_rsa.pub authorized_keys
1. docker build -t tektutor/ansible-ubuntu .
Once the image is built successfully, you should be able to see your custom image with the below command <br>
docker images<br>

**Building a custom Docker CentOS image with with necessary Ansible pre-requisities**
1. git clone https://github.com/tektutor/centos-sshd-passwordless.git
1. cd centos-sshd-passwordless
1. ssh-keygen
1. cp ~/.ssh/id_rsa.pub authorized_keys
1. docker build -t tektutor/ansible-centos .
Once the image is built successfully, you should be able to see your custom image with the below command <br>
docker images

**Running Ansible ad-hoc commands**<br>
1. ansible -i hosts all -m ping
1. ansible -i hosts ubuntu1 -m ping
1. ansible -i hosts all -m shell -a "uptime"
1. ansible -i hosts all -m shell -a "hostname -i"

**Running an Ansible playbook**<br>
ansible-playbook -i hosts install-nginx.yml
