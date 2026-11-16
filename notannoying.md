were setting up totally automated vm packer cloudinit terraform. this is all i got so far

#cloud-config
users:
  - name: noche
    sudo: ALL=(ALL) NOPASSWD:ALL
    shell: /bin/bash
    ssh_authorized_keys: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIMzyZSirVh169zAguVf+T1ZTVAlxaYdt2M8KhOG/svDK noche@hosty
im tryna learn so one single step at a time (aka 1 line) explain deeply wait till i say ok
