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

