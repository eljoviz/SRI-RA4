# SRI · RA4 — Gestión y sincronización en la nube con `rclone`

Memoria técnica y evidencias de la **Práctica 1 (RA4)** del módulo **Servicios de Red e Internet (ASIR)**, centrada en la administración, sincronización, control de ancho de banda, cifrado, publicación web y automatización de almacenamientos en la nube (**Google Drive** y **Dropbox**) mediante `rclone`.

- **Autor:** José Vizuete
- **Entorno:** Ubuntu 26.04 (`cliente`, `2asird@pc215`) con salida a Internet (NAT)
- **Herramienta:** `rclone v1.60.1-DEV` + `fusermount3`
- **Documento principal:** [T1-vizuete.md](./T1-vizuete.md)

---

## Estado de la práctica

| Apartado | Descripción | Criterio | Estado |
| --- | --- | --- | --- |
| **P1** | Configuración de remotos (`gdrive` y `dropbox`), montaje FUSE y verificaciones | `g` | Completado *(pendiente captura de cifrado de `rclone.conf` y `lsd`)* |
| **P2** | Copia, verificación (`check`), sincronización (`sync`, `--dry-run`, `--backup-dir`) y `bisync` | `g` | Completado *(pendiente prueba inversa en `bisync`)* |
| **P3** | Limitación de ancho de banda (`--bwlimit`), horarios y `--transfers` | `e` | Completado |
| **P4** | Cifrado en la nube con remoto `crypt` (`seguro`) | `g` | Completado |
| **P5** | Publicación como servicio HTTP / WebDAV y `rc-web-gui` | `h` | Completado |
| **P6** | Automatización diaria con `systemd` timer / `cron` y `--log-file` | `i` | En progreso |
| **Memoria** | Tabla de riesgos y resolución de incidencias | `i` | En progreso |

---

## Estructura del repositorio

```text
SRI-RA4/
├── README.md           # Índice y estado general de la práctica
├── T1-vizuete.md       # Memoria técnica completa (P1–P6 + Memoria)
└── img/
    └── T1/             # Capturas de pantalla organizadas por apartado (tokens redactados con ***)
```
