# Lab 1: Procesos y señales

## Objetivo
Entender qué es un proceso, cómo inspeccionarlo y cómo detenerlo con señales.

## Ejercicio
1. Obtuve el PID de mi shell con `echo $$` y recorrí la cadena de padres con `ps -p <PID> -o pid,ppid,stat,cmd`.
2. Lancé un proceso que consume CPU (`yes > /dev/null &`) y lo encontré con `ps` y `top`.
3. Lo detuve con `kill -SIGTERM`.
4. Creé un proceso que ignora SIGTERM (`trap "" SIGTERM`) y comprobé que solo `kill -SIGKILL` lo detiene.
5. Fabriqué un zombie (`bash -c 'sleep 1 & exec sleep 60' &`) y lo identifiqué en `ps` con STAT `Z`.
6. Maté al proceso padre y el zombie desapareció.

## Comandos clave
| Comando | Para qué sirve |
|---------|----------------|
| `ps -p <PID> -o pid,ppid,stat,pcpu,cmd` | Ver estado, padre y CPU de un proceso |
| `top` | Monitorear procesos en vivo |
| `kill -SIGTERM <PID>` | Pedir que termine ordenadamente |
| `kill -SIGKILL <PID>` | Forzar la terminación (último recurso) |
| `ps -eo pid,ppid,stat,cmd \| grep -E 'Z\|defunct'` | Buscar zombies |

## Qué aprendí
- SIGTERM se puede ignorar; SIGKILL no, porque lo ejecuta el kernel.
- Un zombie no se puede matar: ya está muerto. Se resuelve actuando sobre su padre.
- Un proceso con STAT `R` usa CPU; uno con `S` está dormido esperando algo.

## Criterio de terminado
Puedo explicar qué es un proceso zombie y cómo se ve en `ps`.