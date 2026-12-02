# Red del laboratorio

## Red default (NAT)
- Bridge: virbr0
- Subred: 192.168.122.0/24
- Gateway: 192.168.122.1
- DHCP: sí (rango 192.168.122.2 - 192.168.122.254)

## VMs
| Nombre | IP | MAC |
|---|---|---|
| ubuntu-24.04 | 192.168.122.107 | 52:54:00:d2:fb:32 |
| ubuntu-24.04-node2 | (pendiente) | (pendiente) |

## Nota
Las IPs son asignadas por DHCP. Para fijarlas, usar netplan en cada VM
o reservar por MAC en el DHCP de virbr0.   
