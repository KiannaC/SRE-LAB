# Lab 3: Disco y memoria

## Objetivo
Entender por qué un disco puede estar "lleno" con espacio libre (inodos) y qué hace Linux cuando un proceso excede su límite de memoria (OOM killer).

## Ejercicio

### Parte 1: Disco e inodos
1. Revisé el estado del disco con `df -h` y `df -i /`.
2. Creé un disco de 50 MB: `dd if=/dev/zero of=disco.img bs=1M count=50`.
3. Lo formateé con `mkfs.ext4 -F disco.img` (12.800 inodos).
4. Lo monté con `sudo mount -o loop disco.img mnt-lab`.
5. Agoté los inodos creando archivos vacíos con `touch` hasta obtener `No space left on device`.
6. Comparé `df -h` (espacio libre) con `df -i` (IUse% = 100%).
7. Mitigué borrando los archivos y verifiqué que `IUse%` volvió a 1%.

### Parte 2: Memoria y OOM killer
1. Revisé la memoria con `free -h`.
2. Confirmé cgroups v2 con `stat -fc %T /sys/fs/cgroup`.
3. Creé un cgroup (`/sys/fs/cgroup/lab-oom`) con `memory.max = 100M` y `memory.swap.max = 0`.
4. Lancé un proceso de Python que pedía 300 MB dentro del cgroup.
5. El proceso murió con `Killed` y código de salida 137.
6. Verifiqué la evidencia en `memory.events` (`oom_kill`) y en `dmesg`.

## Evidencia

| Prueba | Resultado |
|--------|-----------|
| `df -h` sobre el mini disco | Casi vacío, con espacio libre |
| `df -i` sobre el mini disco | `IUse%` = 100%, `IFree` = 0 |
| Error al crear archivos | `No space left on device` |
| Código de salida del proceso | 137 (128 + 9, SIGKILL) |
| `dmesg` | `Memory cgroup out of memory: Killed process ... (python3)` |

## Comandos clave

| Comando | Para qué sirve |
|---------|----------------|
| `df -h` | Ver espacio en bloques por sistema de archivos |
| `df -i` | Ver inodos usados y libres |
| `free -h` | Ver memoria; mirar la columna `available` |
| `cat /sys/fs/cgroup/<grupo>/memory.events` | Ver si hubo OOM kills en un cgroup |
| `sudo dmesg \| grep -i "killed process"` | Buscar OOM kills en el log del kernel |

## Equivalencias con Kubernetes

| Lo que hice | En Kubernetes |
|-------------|---------------|
| `memory.max = 100M` | `resources.limits.memory: 100Mi` |
| Código de salida 137 | `Exit Code: 137` en `kubectl describe pod` |
| `oom_kill 1` en `memory.events` | Motivo `OOMKilled` |

## Qué aprendí
- Un disco puede estar "lleno" con espacio libre: cada archivo necesita un inodo y su cantidad se fija al formatear. Se diagnostica con `df -i`.
- Un `100%` en `df -h` no siempre es una alarma: los montajes de solo lectura (como los snaps) siempre están llenos.
- `Memory cgroup out of memory` indica que el OOM fue por un límite del grupo, no porque se acabara la RAM de la máquina.
- El código 137 significa "murió por SIGKILL" y es el mismo que ve Kubernetes en un pod `OOMKilled`.

## Criterio de terminado
Puedo explicar por qué un disco puede estar "lleno" con espacio libre.