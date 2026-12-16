# Tarea 1 · `rclone` con Google Drive y Dropbox

**Alumno:** José Vizuete  
**Módulo:** SRI · RA4 — Prácticas de transferencia de archivos  
**Máquina:** `cliente` (`2asird@pc215`, Ubuntu 26.04) con salida a Internet (adaptador NAT)

> **Nota de seguridad:** Todos los tokens, contraseñas y claves privadas se han ocultado con `***`.

---

## P1. Configurar los remotos (g)

### 1. Instalación de `rclone` y versión

Se instala `rclone` desde los repositorios de Ubuntu y se comprueba la versión instalada:

```bash
sudo apt install rclone
rclone version
```

- Versión instalada: `rclone v1.60.1-DEV` (`linux/amd64`, `go1.26.0`, Ubuntu 26.04).

![Instalación y rclone version](./img/T1/p1-01-instalacion-version.png)

---

### 2. Creación de los remotos `gdrive` y `dropbox`

#### 2.1. Remoto `gdrive` (tipo `drive`, alcance `drive`)

1. Se inicia el asistente interactivo con `rclone config`, eligiendo `n` (*New remote*) y nombre `gdrive`:

   ![Inicio de rclone config para gdrive](./img/T1/p1-02-gdrive-config-inicio.png)

2. Opcionalmente se crea un proyecto propio (`rclone`) en Google Cloud y se configura la pantalla de consentimiento OAuth:

   ![Proyecto nuevo en Google Cloud](./img/T1/p1-03-gcloud-proyecto.png)

   ![Pantalla de consentimiento OAuth en Google Cloud](./img/T1/p1-04-gcloud-oauth-marca.png)

3. Se selecciona el almacenamiento `18 / Google Drive (drive)` y se configura el acceso:

   ![Selección de almacenamiento drive](./img/T1/p1-05-gdrive-storage-clientid.png)

4. Se elige el alcance `1` (`drive`: acceso completo a todos los archivos):

   ![Selección de scope drive](./img/T1/p1-06-gdrive-scope.png)

5. Se utiliza la configuración automática (`Use auto config? -> y`), que abre el navegador para autorizar a `rclone` y devuelve `Success!`:

   ![Auto config OAuth para gdrive](./img/T1/p1-07-gdrive-autoconfig.png)

   ![Autorización completada en navegador](./img/T1/p1-08-gdrive-success.png)

   ![Listado de remotos con gdrive creado](./img/T1/p1-09-gdrive-listado.png)

#### 2.2. Remoto `dropbox` (tipo `dropbox`)

1. Se añade un nuevo remoto `dropbox` seleccionando `13 / Dropbox (dropbox)` y autenticación automática (`Use auto config? -> y`):

   ![Configuración del remoto dropbox](./img/T1/p1-10-dropbox-config.png)

2. Se concede permiso a `rclone` en la web de Dropbox:

   ![Autorización OAuth en Dropbox](./img/T1/p1-11-dropbox-oauth.png)

3. El remoto queda guardado y visible en `Current remotes` (token ocultado por seguridad):

   ![Configuración de dropbox completada](./img/T1/p1-12-dropbox-completado.png)

---

### 3. Protección de `rclone.conf` con contraseña

> *[Pendiente de captura]*: Ejecutar `rclone config` → `s) Set configuration password` y comprobar que `~/.config/rclone/rclone.conf` queda cifrado sin mostrar los tokens.

---

### 4. Evidencias de los remotos y montaje

Comprobación de espacio en `dropbox:` con `rclone about dropbox:`:

```bash
rclone about dropbox:
```

![rclone about dropbox:](./img/T1/p1-13-rclone-about-dropbox.png)

Montaje local de carpetas remotas mediante FUSE (`rclone mount`) y verificación en el gestor de archivos:

```bash
rclone mount gdrive:/asirra4 Escritorio/asirra42/
rclone mount dropbox:rclone:/ Escritorio/dropbox/ --vfs-cache-mode writes --daemon
```

![Montaje de gdrive en local](./img/T1/p1-14-rclone-mount-gdrive.png)

![Carpeta montada en el gestor de archivos](./img/T1/p1-15-nautilus-asirra42.png)

![Montaje de dropbox en segundo plano con vfs-cache-mode writes](./img/T1/p1-16-rclone-mount-dropbox.png)

> *[Pendiente de completar evidencias]*: `rclone listremotes`, `rclone lsd gdrive:`, `rclone lsd dropbox:` y `rclone about gdrive:`.

---

## P2. Copiar, comparar y sincronizar (g)

> **Nota:** En las pruebas de este apartado se trabajó sobre la carpeta `gdrive:/par` hacia `dropbox:/asir`.

### 1 y 2. Copia inicial y comprobación (`rclone copy` y `rclone check`)

Se realiza la copia de los 20 archivos y se verifica la integridad con `rclone check`:

```bash
rclone copy gdrive:/par dropbox:/asir -P
rclone check gdrive:/par dropbox:/asir -P
```

Resultado de `rclone check`: `0 differences found`, `20 matching files` (`Checks: 20 / 20, 100%`).  
*(El aviso `No common hash found - not using a hash for checks` es normal entre Google Drive y Dropbox porque no comparten algoritmo de hash, por lo que `rclone` valida existencia y tamaño).*

![rclone check sin diferencias](./img/T1/p2-01-rclone-check.png)

---

### 3. Sincronización con `--dry-run`, `sync` real y `--backup-dir`

Tras realizar cambios en Google Drive (`gdrive:/par`), se ejecuta primero una simulación con `--dry-run -v`:

```bash
rclone sync gdrive:/par dropbox:/asir --dry-run -v
```

**Explicación de la salida del `--dry-run`:**
- `Práctica3.33.odt: Skipped copy as --dry-run is set (size 62.602Ki)`: detecta un fichero nuevo/modificado en el origen (`gdrive:/par`) que copiaría al destino (`62.602 KiB`), pero lo omite al estar en modo simulación.
- `ospf_bgp.rar: Skipped delete as --dry-run is set (size 63.584Ki)`: detecta que este fichero ya no está en el origen y lo eliminaría de `dropbox:/asir`, pero no lo borra por la simulación.
- `Práctica3.3_Resuelta_c (1).odt: Skipped delete as --dry-run is set (size 62.602Ki)`: mismo comportamiento, pendiente de borrado en destino.
- `ospf_bgp (1).rar: Skipped delete as --dry-run is set (size 63.584Ki)`: mismo comportamiento, pendiente de borrado en destino.
- Resumen (`Checks: 20 / 20`, `Deleted: 3 (files)`, `Transferred: 1 / 1`): indica que tras revisar 20 ficheros, la sincronización real transferirá 1 archivo y borrará 3 en el destino.

A continuación se lanza el `sync` real y posteriormente se repite tras otro borrado usando `--backup-dir dropbox:papelera-ra4`:

```bash
rclone sync gdrive:/par dropbox:/asir -v
rclone sync gdrive:/par dropbox:/asir --backup-dir dropbox:papelera-ra4 -v
```

Con `--backup-dir`, en lugar de eliminar `Práctica3.3_Resuelta_c.odt` definitivamente de Dropbox, `rclone` lo mueve en el servidor (`Moved (server-side)` / `Moved into backup dir`) a `dropbox:papelera-ra4`.

![rclone sync --dry-run, sync real y --backup-dir](./img/T1/p2-02-rclone-sync-dryrun-backup.png)

---

### 4. Sincronización bidireccional (`rclone bisync`)

1. Se inicializa el estado de `bisync` con `--resync`:

```bash
rclone bisync gdrive:/par dropbox:/asir --resync -v
```

2. Se crea un fichero nuevo en Drive (`T1_Tuneles_SSH_AWS_Jose_Vizuete.pdf`) y se ejecuta `bisync` sin `--resync`:

```bash
rclone bisync gdrive:/par dropbox:/asir -v
```

`rclone bisync` detecta el archivo nuevo en `Path1` (`gdrive:par/`) y lo copia a `Path2` (`dropbox:asir/`), actualizando los listados con `Bisync successful`.

![rclone bisync --resync y bisync](./img/T1/p2-03-rclone-bisync.png)

> *[Pendiente]*: Probar también la creación de un fichero distinto en `Path2` (Dropbox) para evidenciar la copia en sentido inverso (`Path2 -> Path1`).

---

## P3. Limitar el uso (e)

*[En desarrollo...]*

---

## P4. Cifrado en la nube (g)

*[Pendiente]*

---

## P5. El navegador como cliente (h)

*[Pendiente]*

---

## P6. Automatizar (i)

*[Pendiente]*

---

## Memoria (i)

### Tabla comparativa de comandos (`copy` / `sync` / `move` / `bisync`)

| Comando | Qué hace | Riesgo |
| --- | --- | --- |
| `copy` | Copia ficheros nuevos o modificados de origen a destino. | **Bajo:** nunca borra archivos en el destino, aunque sí sobrescribe si cambian en origen. |
| `sync` | Hace que el destino sea idéntico al origen (copia y **borra**). | **Alto:** elimina en el destino cualquier archivo que no exista en el origen (mitigable con `--dry-run` o `--backup-dir`). |
| `move` | Mueve ficheros de origen a destino (los borra del origen tras copiar). | **Medio-Alto:** elimina los archivos del origen una vez transferidos. |
| `bisync` | Sincronización bidireccional entre dos rutas (`Path1` y `Path2`). | **Alto:** si se borra o hay conflictos en ambos lados sin cuidado puede propagar borrados; requiere `--resync` inicial. |

### Problemas encontrados y soluciones
*[Se completará al finalizar P3–P6]*
