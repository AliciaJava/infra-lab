# Troubleshooting: distribución del teclado en la VM

## Problema

Al escribir en la consola de `ubuntu-24.04`, algunos símbolos no coincidían con las teclas pulsadas. Por ejemplo, el guion aparecía como una barra y otros caracteres estaban desplazados.

## Causa identificada

La distribución del teclado configurada dentro de Ubuntu no correspondía con la distribución española. La configuración del sistema invitado y la del host son independientes.

## Diagnóstico

Identificar el disco asociado a la VM:

```bash
sudo virsh domblklist ubuntu-24.04 --details
```

Antes de modificarlo, comprobar que la VM está apagada:

```bash
sudo virsh shutdown ubuntu-24.04
sudo virsh domstate ubuntu-24.04
```

Continuar solo cuando el estado indique `shut off`.

## Solución aplicada

Sustituir la ruta del ejemplo por la ruta real del disco identificada anteriormente:

```bash
DISK="/ruta/real/al/disco"
sudo virt-customize -a "$DISK" \
  --run-command "printf '%s\n' 'XKBLAYOUT=es' 'XKBVARIANT=' 'XKBOPTIONS=' > /etc/default/keyboard"
sudo virsh start ubuntu-24.04
```

## Verificación

Abrir la consola de la VM y probar los símbolos que aparecían incorrectamente. Si el problema continúa, comprobar también la distribución configurada en el host y en el visor de consola.

## Resultado

La distribución española quedó configurada dentro de la VM y los símbolos se pudieron probar de nuevo desde la consola.
