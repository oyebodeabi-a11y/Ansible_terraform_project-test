# Ansible_terraform_project-test
This is a project test to provision multiple instances automatically and having a master controller to manage the instances. 

In the ansible controller:
For department a:
ansible -i inventory all -a "mkdir abi"
echo "i am working remotely" >> abi.txt
ls
cat abi.txt


