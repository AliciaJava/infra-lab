# infra-lab

**Laboratorio personal de infraestructura, virtualización y automatización.**

> **Equipo actual:** Ubuntu 24 · 12 GB de RAM · SSD de 256 GB.
> **Enfoque:** Probar y documentar, no es un entorno de producción.

## Objetivos

- Administrar el host Linux y sus máquinas virtuales.
- Automatizar tareas repetibles con Ansible.
- Practicar virtualización con KVM y libvirt.
- Aprender redes y almacenamiento mediante ejercicios pequeños.
- Documentar decisiones, comandos y resultados para poder repetirlos.

## VMs

| Nombre | SO | RAM | vCPUs | Disco |
|--------|-----|-----|-------|-------|
| ubuntu-24.04 | Ubuntu 24.04 LTS | 4G | 2 | 20G |
| ubuntu-24.04-node2 | Ubuntu 24.04 LTS | 2G | 1 | 10G |   

## Uso rápido

Ver [runbook de creación de VMs](docs/runbooks/create-vm.md).

| Acción | Comando |
|--------|---------|
| Crear VM | `sudo virt-install --name <nombre> --ram 4096 --vcpus 2 ...` |
| Ver IP | `sudo virsh domifaddr <nombre>` |
| Conectar | `ssh aliciaserver@<ip>` |

## Ansible

Ver [runbook de Ansible](docs/runbooks/ansible-setup.md).

| Acción | Comando |
|--------|---------|
| Probar conexión | `ansible -i ~/infra-lab/automation/ansible/inventories/hosts.yml all -m ping` |
| Ejecutar playbook | `ansible-playbook -i ~/infra-lab/automation/ansible/inventories/hosts.yml ~/infra-lab/automation/ansible/playbooks/setup.yml`

## Estado (2026-11-20)

- VM `ubuntu-24.04` creada con cloud image + cloud-init
- IP: asignada por DHCP en la red NAT de libvirt
- Usuario: aliciaserver
- SSH operativo
- Kernel: 6.8.0-151-generic
- Ansible instalado en el host
- Nginx desplegado en la VM vía playbook

## Hardware y decisiones técnicas

| Recurso | Situación actual | Decisión |
| --- | --- | --- |
| Memoria | 12 GB de RAM | Limitar VMs a 6–7 GB conjuntos |
| Almacenamiento | SSD de 256 GB | Discos dinámicos, control de espacio |
| CPU | Pendiente de documentar | Comprobar virtualización antes de cargar |
| Red física | Pendiente de documentar | NAT de libvirt; bridge/VLAN solo con necesidad |

## Decisiones

- **Cloud-init + cloud image** para crear VMs (reproducible, sin instalador interactivo).
- **NAT al principio:** conectividad sin tocar la red física.
 **VLAN, bonding, Ceph, OpenStack:** aplazados hasta tener nodos o caso de uso claro.
- **No guardar imágenes de VM ni secretos en Git.**

---   
Ver [decisiones técnicas completas](docs/decisions/tech-choices.md).   

## Estructura del repositorio

- `virtualization/kvm/`: cloud-init, redes y VMs (KVM/QEMU + libvirt).
- `virtualization/lxd/`: contenedores de sistema (LXD).
- `containers/`: Docker Compose.
- `automation/ansible/`: inventarios, playbooks y roles.
- `networking/`: VLAN, bonding, iptables.
- `storage/`: Ceph, iSCSI, NFS.
- `orchestration/`: CloudStack, MicroCloud, OpenStack.
- `docs/`: runbooks, decisiones y apuntes.
- `scripts/`: scripts utilitarios.   

## Progreso

### 2026-12-02 — Sesión: desbloqueo VM + Ansible unificado

### 2026-12-02 — Desbloqueo VM + Ansible unificado

**VM `ubuntu-24.04`:**
- Arrancada (estaba apagada, nombre correcto: `ubuntu-24.04` no `ubuntu-26.04`)
- Contraseña reseteada con `virt-customize --root-password`
- Keymap español fijado en disco (`virt-customize --run-command`)
- `openssh-server` instalado y activo
- IP actual: `192.168.122.107` (DHCP, puede cambiar)
- SSH key ed25519 configurada (sin contraseña)

**Ansible:**
- Detectada duplicidad: `ansible/` (raíz) vs `automation/ansible/`
- Unificado en `automation/ansible/` (eliminado `ansible/` de raíz)
- `ansible.cfg` actualizado (inventory, key, host_key_checking)
- `inventories/hosts.yml` con grupo `vms`
- Playbook `first-task.yml` ejecutado OK: apt upgrade, sshd, ufw

**Pendiente:**
- [ ] Arrancar `ubuntu-24.04-node2` + SSH key + añadir a inventory
- [ ] Fijar IPs (reserva DHCP o netplan)
- [ ] Documentar red y almacenamiento en `docs/`
- [ ] Roles reutilizables en `automation/ansible/roles/`   

## Troubleshooting

- [QEMU: Consola gráfica no funcional bajo Wayland](docs/troubleshooting/qemu-wayland-vnc.md)
- [Segunda VM: disco vacío y cloud-init sin inyectar clave SSH](#segunda-vm-disco-vacío-y-cloud-init-sin-inyectar-clave-ssh)
- [Teclado en VM: símbolos incorrectos (guion se convertía en /)](#teclado-en-vm-símbolos-incorrectos)   

### Segunda VM: disco vacío y cloud-init sin inyectar clave SSH

**Causa 1 — Disco vacío:**

`--disk path=...,size=10` crea un disco en blanco, no copia la cloud image.

**Solución:** Usar la cloud image directamente como disco:

    sudo cp noble-server-cloudimg-amd64.img ubuntu-24.04-node2.img
    sudo virt-install \
      --name ubuntu-24.04-node2 \
      --ram 2048 \
      --vcpus 1 \
      --disk path=/var/lib/libvirt/images/ubuntu-24.04-node2.img,format=raw \
      --network network=default \
      --os-variant ubuntu24.04 \
      --import \
      --noautoconsole

**Causa 2 — Cloud-init no inyecta `ssh_authorized_keys`:**

El usuario se crea pero la clave no llega a `authorized_keys`.

**Solución:** Inyectar la clave con `virt-customize` antes de arrancar:

    sudo virsh destroy ubuntu-24.04-node2
    sudo virt-customize -a /var/lib/libvirt/images/ubuntu-24.04-node2.img \
      --run-command "mkdir -p /home/aliciaserver/.ssh" \
      --run-command "echo 'ssh-ed25519 <clave-publica>' > /home/aliciaserver/.ssh/authorized_keys" \
      --run-command "chown -R aliciaserver:aliciaserver /home/aliciaserver/.ssh" \
      --run-command "chmod 700 /home/aliciaserver/.ssh" \
      --run-command "chmod 600 /home/aliciaserver/.ssh/authorized_keys"
    sudo virsh start ubuntu-24.04-node2

**Nota:** Si el usuario ya existe (creado por cloud-init), omitir `useradd` — da error.   

### Teclado en VM: símbolos incorrectos (guion se convertía en /)

**Síntoma:** Al escribir en la consola de la VM (VNC/virt-viewer), el guion `-` aparecía como `/` y otros símbolos estaban desfasados.

**Causa:** El keymap del guest estaba en `en-US` (o similar) en lugar de `es`.

**Solución:** Corregir el keymap en el disco con la VM apagada:

```bash
sudo virsh destroy ubuntu-24.04
sudo virt-customize -a /var/lib/libvirt/images/ubuntu-24.04.qcow2 \
  --run-command "echo 'XKBLAYOUT=es' > /etc/default/keyboard && echo 'XKBVARIANT=' >> /etc/default/keyboard && echo 'XKBOPTIONS=' >> /etc/default/keyboard"
sudo virsh start ubuntu-24.04   


### Checklist general

- [x] Preparar el host para KVM/libvirt
- [x] Crear la primera VM (cloud-init)
- [x] SSH operativo en la VM
- [x] Ansible instalado y primer playbook (nginx)
- [x] Role nginx reutilizable
- [x] Documentar CPU y red física
- [x] LXD instalado y primer contenedor
- [x] Docker / contenedores
- [x] Segunda VM / multi-nodo
- [ ] Arrancar `ubuntu-24.04-node2` + SSH key + añadir a inventory
- [ ] Fijar IPs (reserva DHCP o netplan)
- [ ] Documentar red y almacenamiento en `docs/`
- [ ] Roles reutilizables en `automation/ansible/roles/`
- [ ] Red aislada o bridge
- [ ] Ampliar el laboratorio   
