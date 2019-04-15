Run the following command 

 sudo apt-get install qemu-kvm libvirt-bin virtinst bridge-utils cpu-checker

Verify that your machine supports it with the following command 

 kvm-ok

If you receive the following, you are OK if not sorry you are not aible 

INFO: /dev/kvm exists
KVM acceleration can be used

Next add your user to use libvirtd and kvm 

sudo adduser `id -un` libvirtd
sudo adduser `id -un` kvm

Verify your if you have permissions 

As mentioned in the comments, starting with Ubuntu 18.04 and Linux Mint Tara you need to first sudo apt install qemu-kvm.

To check the ownership of /dev/kvm use

ls -al /dev/kvm
The user was root, the group kvm. To check which users are in the kvm group, use

grep kvm /etc/group
This returned

kvm:x:some_number:
on my system: as there is nothing rightwards of the final :, there are no users in the kvm group.

To add your user to the kvm group, you could use

sudo adduser $USER kvm




