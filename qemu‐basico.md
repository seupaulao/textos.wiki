
1. criando uma imagem

qemu-img create -f qcow2 alpine.qcow2 8G

2. iniciando uma ISO 

qemu-system-x86_64 -m 2048 -nic user -boot d -cdrom alpine-virt-3.20.3-x86_64.iso -hda alpine.qcow2 -display gtk -enable-kvm

// opcional = remova -enable-kvm, pode ser que o hardware não suporte isto

3. booting, sem CD

qemu-system-x86_64 -m 512 -nic user -hda alpine.qcow2

4. rodando em Live mode

qemu-system-x86_64 -m 512 -nic user -boot d -cdrom alpine-3.20.3-x86_64.iso --accel kvm


