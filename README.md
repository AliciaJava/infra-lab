# infra-lab

**Laboratorios de infraestructura implementados y documentados de forma reproducible.**

`infra-lab` reúne prácticas de virtualización, automatización, redes y almacenamiento. Cada laboratorio documenta su configuración, los pasos realizados, las decisiones técnicas y los problemas encontrados.

> **Entorno de referencia:** Ubuntu 24, 12 GB de RAM y SSD de 256 GB.
> **Alcance:** entorno doméstico de pruebas; no destinado a producción.

## Objetivos del proyecto

- Mantener laboratorios de infraestructura que puedan repetirse y verificarse.
- Documentar las configuraciones y los procedimientos usados en cada práctica.
- Registrar decisiones, limitaciones y soluciones a problemas técnicos.
- Avanzar desde una VM individual hacia escenarios con varios nodos.

## Entorno actual

| Recurso | Configuración |
| --- | --- |
| Sistema del host | Ubuntu 24 |
| Memoria | 12 GB |
| Almacenamiento | SSD de 256 GB |
| Hipervisor | KVM/QEMU y libvirt |
| Red inicial de las VMs | NAT de libvirt |

Las direcciones IP de las VMs se asignan mediante DHCP y pueden cambiar. Consulta el inventario de Ansible para la configuración vigente.

## Inventario de máquinas virtuales

| VM | Sistema operativo | RAM | vCPU | Disco | Estado |
| --- | --- | ---: | ---: | ---: | --- |
| `ubuntu-24.04` | Ubuntu 24.04 LTS | 4 GB | 2 | 20 GB | Operativa |
| `ubuntu-24.04-node2` | Ubuntu 24.04 LTS | 2 GB | 1 | 10 GB | En preparación |

## Estado y evolución

### Base del laboratorio

- Creación de `ubuntu-24.04` mediante cloud image y cloud-init.
- Acceso SSH a la VM principal mediante clave.
- Ansible instalado en el host.
- Configuración de Ansible consolidada en `automation/ansible/`.
- Primer playbook ejecutado para actualizar paquetes y configurar servicios del sistema.
- Despliegue de Nginx registrado en la documentación previa del proyecto.

### Siguiente hito: segundo nodo

El próximo objetivo es preparar `ubuntu-24.04-node2`:

1. Arrancar la VM.
2. Configurar y comprobar el acceso SSH mediante clave.
3. Añadir la VM al inventario de Ansible.
4. Verificar la conexión desde Ansible.

El hito se considerará completado cuando la VM arranque, el acceso SSH funcione y Ansible pueda comunicarse con ella.

## Hoja de ruta

| Área | Estado | Próximo paso |
| --- | --- | --- |
| KVM/libvirt y primera VM | Implementado | Mantener los procedimientos actualizados |
| Configuración base de Ansible | Implementada | Incorporar el segundo nodo al inventario |
| Laboratorio de varios nodos | En preparación | Completar el hito de `ubuntu-24.04-node2` |
| Roles reutilizables de Ansible | Pendiente | Crear y documentar los primeros roles |
| Redes avanzadas y almacenamiento | Planificado | Ampliar los laboratorios cuando estén definidos sus procedimientos |
| Orquestación | Planificado | Documentar pruebas cuando se incorporen al entorno |

## Documentación

- [Crear una máquina virtual](docs/runbooks/create-vm.md)
- [Configurar Ansible](docs/runbooks/ansible-setup.md)
- [Decisiones técnicas](docs/decisions/tech-choices.md)
- [Límites del hardware](docs/decisions/hardware-limits.md)
- [Red del laboratorio](docs/network.md)
- [Almacenamiento](docs/storage.md)

## Troubleshooting

Cada informe documenta el problema, las causas, el diagnóstico, la solución y su verificación.

- [Troubleshooting: segunda VM, disco de arranque y clave SSH](docs/troubleshooting/second-vm-cloud-init-ssh.md)
- [Troubleshooting: distribución del teclado en la VM](docs/troubleshooting/keyboard-layout-vm.md)
- [Troubleshooting: consola gráfica de QEMU bajo Wayland](docs/troubleshooting/qemu-wayland-vnc.md)


## Estructura del repositorio

automation/       Inventarios, playbooks y roles de Ansible
containers/       Configuraciones de contenedores
docs/             Runbooks, decisiones y solución de problemas
networking/       Laboratorios de red
orchestration/    Laboratorios de orquestación
storage/          Laboratorios de almacenamiento
virtualization/   Configuraciones de KVM/libvirt y LXD

### Checklist general

Entiendo: quieres que se muestre como Markdown renderizado, no dentro de un bloque con botón de copiar. Puedes dejarlo así:

## Estructura del repositorio

- `automation/` — Inventarios, playbooks y roles de Ansible.
- `containers/` — Configuraciones de contenedores.
- `docs/` — Runbooks, decisiones técnicas y troubleshooting.
- `networking/` — Laboratorios de red.
- `orchestration/` — Laboratorios de orquestación.
- `storage/` — Laboratorios de almacenamiento.
- `virtualization/` — Configuraciones de KVM/libvirt y LXD.

## Progreso del proyecto

### Completado

- [x] Preparar el host para KVM/libvirt.
- [x] Crear la primera VM mediante cloud-init.
- [x] Habilitar el acceso SSH a la VM.
- [x] Instalar Ansible y ejecutar el primer playbook.
- [x] Desplegar Nginx mediante Ansible.
- [x] Instalar LXD y crear un contenedor.
- [x] Configurar Docker y los contenedores del laboratorio.

### En curso

- [ ] Arrancar `ubuntu-24.04-node2`, configurar su clave SSH y añadirla al inventario de Ansible.

### Pendiente

- [ ] Documentar los límites de CPU y la red física del host.
- [ ] Completar la documentación de red y almacenamiento en `docs/`.
- [ ] Crear roles reutilizables en `automation/ansible/roles/`.
- [ ] Fijar las direcciones IP mediante una reserva DHCP o una configuración de red.
- [ ] Probar una red aislada o en modo bridge.
- [ ] Ampliar el laboratorio con nuevos escenarios de infraestructura.
