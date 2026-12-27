# Lab 2: Redes

## Objetivo
Distinguir en qué capa falla una conexión (DNS, red, puerto o aplicación) usando `ss`, `curl`, `dig` y `tcpdump`.

## Ejercicio
1. Levanté un servidor web con `python3 -m http.server 8080 --directory /tmp/web &`.
2. Comprobé que el puerto escuchaba con `ss -tlnp | grep 8080`.
3. Hice una petición con `curl -v http://localhost:8080` y obtuve `200 OK`.
4. Provoqué un `Connection refused` consultando un puerto sin servicio (`curl -v http://localhost:9999`, código 7).
5. Provoqué un fallo de DNS con `dig` y `curl` sobre un dominio inexistente (`NXDOMAIN`, código 6).
6. Capturé el tráfico con `sudo tcpdump -i lo -n port 8080` y vi el handshake TCP completo (12 paquetes).
7. Capturé un puerto cerrado (`port 9999`) y vi `[S]` seguido de `[R.]`.
8. Detuve el servidor con `kill <PID>`.

## Árbol de diagnóstico

| Síntoma | Qué significa | Capa | Herramienta |
|---------|---------------|------|-------------|
| `curl: (6) Could not resolve host` / `NXDOMAIN` | El nombre no existe o no se puede traducir | DNS | `dig` |
| `curl: (7) Connection refused` | La máquina responde, pero nada escucha en ese puerto | Puerto | `ss -tlnp` |
| `Connection timed out` | Nadie responde (firewall o máquina caída) | Red | `ping`, `traceroute` |
| `HTTP 404 / 500` | Conectó, pero la app respondió con error | Aplicación | `curl -v` |

## Lo que se ve en `tcpdump`

| Captura | Significado |
|---------|-------------|
| `[S]` y vuelve `[S.]` | Conexión establecida |
| `[S]` repetido sin respuesta | Timeout |
| `[S]` y vuelve `[R.]` | Connection refused |

## Comandos clave

| Comando | Para qué sirve |
|---------|----------------|
| `ss -tlnp` | Ver puertos TCP en escucha y su proceso |
| `curl -v <url>` | Ver el diálogo HTTP completo |
| `dig <dominio>` | Consultar DNS y ver el `status` |
| `sudo tcpdump -i lo -n port <N>` | Capturar paquetes de un puerto |

## Qué aprendí
- `Connection refused` y `timeout` son fallos distintos: en el primero la máquina responde, en el segundo no.
- `curl` prueba IPv6 antes que IPv4; un fallo en `::1` seguido de éxito en `127.0.0.1` es normal si el servidor solo escucha en IPv4.
- `tcpdump` muestra lo que realmente viaja por la red, y confirma lo que `curl` y `ss` sugieren.

## Criterio de terminado
Puedo distinguir un fallo de DNS de uno de conexión o de aplicación.