# Troubleshooting: segunda VM, disco de arranque y clave SSH

## Contexto

Durante la preparación de `ubuntu-24.04-node2` aparecieron dos problemas relacionados: la VM no arrancaba desde un sistema operativo y el usuario de la VM no podía autenticarse mediante SSH.

- La VM no arrancaba desde Ubuntu o no encontraba un disco de arranque válido.
- La cuenta `aliciaserver` existía, pero el acceso SSH con clave pública fallaba.
- Se consideró crear de nuevo el usuario para solucionar el problema de autenticación.

## Diagnóstico

Primero, comprobar el estado de la VM y qué discos tiene asociados:

```bash
sudo virsh domstate ubuntu-24.04-node2
sudo virsh domblklist ubuntu-24.04-node2 --details
```

Después, consultar el formato real del disco identificado:

```bash
qemu-img info /ruta/real/al/disco
```

Sustituye la ruta de ejemplo por la que aparece en el inventario de discos. No deduzcas el formato a partir de la extensión del archivo.

## Causas identificadas

### El disco creado estaba vacío

La opción `--disk path=...,size=10` crea un disco nuevo de ese tamaño, pero no instala Ubuntu ni copia una cloud image. Por tanto, aunque libvirt pueda asociar ese disco a la VM, no necesariamente contiene un sistema operativo desde el que arrancar.

Para usar una cloud image como sistema de arranque, hay que asociar la imagen correcta y crear la VM usando el disco existente, por ejemplo mediante `virt-install --import`. El formato indicado a libvirt debe coincidir con el formato real que muestra `qemu-img info`.

### La clave SSH no estaba instalada en el usuario existente

La cuenta `aliciaserver` ya había sido creada en el sistema invitado, pero la clave pública no había quedado instalada en `authorized_keys`. Volver a crear la cuenta no resuelve la ausencia de la clave y puede generar un error si el usuario ya existe.

## Solución aplicada

### 1. Comprobar y corregir el disco de arranque

Identifica el disco con `virsh domblklist` y verifica su formato con `qemu-img info`. Si la VM está asociada a un disco vacío, debe utilizarse una cloud image válida como disco de sistema. Al definir la VM, utiliza `--import` y el formato de disco confirmado.

### 2. Instalar la clave pública

Apaga la VM de forma ordenada antes de modificar su disco:

```bash
sudo virsh shutdown ubuntu-24.04-node2
sudo virsh domstate ubuntu-24.04-node2
```

Continúa cuando el estado indique `shut off`. Si la clave pública del host está en `~/.ssh/id_ed25519.pub`, instálala en el usuario existente:

```bash
sudo virt-customize \
  -a /ruta/real/al/disco \
  --ssh-inject "aliciaserver:file:$HOME/.ssh/id_ed25519.pub"
```

Sustituye `/ruta/real/al/disco` por la ruta identificada anteriormente. Usa la clave **pública** (`.pub`); no copies ni publiques la clave privada.

Arranca de nuevo la VM:

```bash
sudo virsh start ubuntu-24.04-node2
```

## Verificación

Consulta la dirección asignada a la VM:

```bash
sudo virsh domifaddr ubuntu-24.04-node2
```

Prueba el acceso SSH usando la dirección obtenida:

```bash
ssh -i ~/.ssh/id_ed25519 aliciaserver@<IP_DE_LA_VM>
```

La dirección puede cambiar porque se asigna mediante DHCP. Si el acceso falla, vuelve a comprobar el estado de la VM, la ruta del disco, la clave pública usada y que el usuario exista en el sistema invitado.

## Conclusiones

- Crear un disco con `size=` no instala un sistema operativo.
- Una cloud image debe usarse como disco de arranque y la definición de la VM debe indicar su formato real.
- Si el usuario ya existe, se debe corregir la configuración de su clave SSH, no crear la cuenta de nuevo.
- Las claves privadas no se copian a la VM ni se guardan en el repositorio.

