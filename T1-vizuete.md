# Tarea 1 · Gestión y sincronización en la nube con `rclone` (Google Drive y Dropbox)

**Alumno:** José Vizuete  
**Módulo:** SRI · RA4 — Prácticas de transferencia de archivos  
**Máquina:** `cliente` (`2asird@pc215`, Ubuntu 26.04, kernel `7.0.0-48-generic x86_64`) con salida a Internet (adaptador NAT)

> **Política de seguridad:** Todas las contraseñas, tokens OAuth de `rclone` y claves privadas se han ocultado con `***`.

---

## Índice

- [P1. Configurar los remotos (g)](#p1-configurar-los-remotos-g)
- [P2. Copiar, comparar y sincronizar (g)](#p2-copiar-comparar-y-sincronizar-g)
- [P3. Limitar el uso (e)](#p3-limitar-el-uso-e)
- [P4. Cifrado en la nube (g)](#p4-cifrado-en-la-nube-g)
- [P5. El navegador como cliente (h)](#p5-el-navegador-como-cliente-h)
- [P6. Automatizar (i)](#p6-automatizar-i)
- [Memoria (i)](#memoria-i)

---

## P1. Configurar los remotos (g)

### 1. Instalación de `rclone` y comprobación de versión

Se instala `rclone` desde los repositorios oficiales de Ubuntu y se verifica la versión instalada:

```bash
sudo apt install rclone
rclone version
```

**Resultado obtenido:**
- `rclone v1.60.1-DEV`
- `os/version: ubuntu 26.04 (64 bit)` / `os/kernel: 7.0.0-48-generic (x86_64)`
- `go/version: go1.26.0`

![Instalación y rclone version](./img/T1/p1-01-instalacion-version.png)

---

### 2. Creación de los remotos `gdrive` y `dropbox`

#### 2.1. Remoto `gdrive` (tipo `drive`, alcance `drive`)

1. Se lanza el asistente interactivo `rclone config`, seleccionando `n` (*New remote*) y asignando el nombre `gdrive`:

   ![Inicio de rclone config para gdrive](./img/T1/p1-02-gdrive-config-inicio.png)

2. Se crea un proyecto en Google Cloud (`rclone`) y se configura la pantalla de consentimiento OAuth en *Google Auth Platform*:

   ![Proyecto nuevo en Google Cloud](./img/T1/p1-03-gcloud-proyecto.png)

   ![Pantalla de consentimiento OAuth en Google Cloud](./img/T1/p1-04-gcloud-oauth-marca.png)

3. En el asistente de `rclone`, se selecciona el tipo de almacenamiento `18 / Google Drive (drive)`:

   ![Selección de almacenamiento drive](./img/T1/p1-05-gdrive-storage-clientid.png)

4. Se elige el alcance (`scope`) `1` (`drive`: acceso completo a todos los archivos de Google Drive, excluyendo *Application Data Folder*):

   ![Selección de scope drive](./img/T1/p1-06-gdrive-scope.png)

5. Se utiliza la autenticación automática (`Use auto config? -> y`), que levanta un callback local en `http://127.0.0.1:53682/`, abre el navegador para autorizar la cuenta y finaliza con `Success!`:

   ![Auto config OAuth para gdrive](./img/T1/p1-07-gdrive-autoconfig.png)

   ![Autorización completada en navegador](./img/T1/p1-08-gdrive-success.png)

   ![Listado de remotos con gdrive creado](./img/T1/p1-09-gdrive-listado.png)

#### 2.2. Remoto `dropbox` (tipo `dropbox`)

1. Se añade un segundo remoto llamado `dropbox` eligiendo `13 / Dropbox (dropbox)`, dejando `client_id` y `client_secret` por defecto y activando `Use auto config? -> y`:

   ![Configuración del remoto dropbox](./img/T1/p1-10-dropbox-config.png)

2. Se autoriza la aplicación `rclone` en la interfaz web de Dropbox:

   ![Autorización OAuth en Dropbox](./img/T1/p1-11-dropbox-oauth.png)

3. Se confirma la creación (`y`) y ambos remotos (`dropbox` y `gdrive`) quedan registrados en `Current remotes` (el token OAuth se ha tapado con `***` por seguridad):

   ![Configuración de dropbox completada](./img/T1/p1-12-dropbox-completado.png)

---

### 3. Protección de `rclone.conf` con contraseña

> *[Pendiente de captura]*: Ejecutar `rclone config` → `s) Set configuration password` y verificar con `cat ~/.config/rclone/rclone.conf` que el fichero queda cifrado (`RCLONE_ENCRYPT_V0`) sin exponer tokens en texto plano.

---

### 4. Comprobaciones, evidencias y montaje FUSE

#### Consulta de cuota y espacio (`rclone about`)

```bash
rclone about dropbox:
```

**Resultado:** `Total: 2 GiB`, `Used: 41 B`, `Free: 2.000 GiB`.

![rclone about dropbox:](./img/T1/p1-13-rclone-about-dropbox.png)

#### Montaje local de unidades remotas (`rclone mount`)

Se comprueba el acceso como sistema de archivos local mediante FUSE (`fusermount3`):

```bash
# Montaje de carpeta de Google Drive en primer plano
rclone mount gdrive:/asirra4 Escritorio/asirra42/

# Montaje de Dropbox en segundo plano con caché de escritura
rclone mount dropbox:rclone:/ Escritorio/dropbox/ --vfs-cache-mode writes --daemon
```

> **Nota técnica:** El parámetro `--vfs-cache-mode writes` habilita la caché local de escritura para garantizar compatibilidad al abrir, editar y guardar archivos directamente desde el gestor de archivos o aplicaciones locales. `--daemon` ejecuta el montaje en segundo plano.

![Montaje de gdrive en local](./img/T1/p1-14-rclone-mount-gdrive.png)

![Carpeta montada en el gestor de archivos](./img/T1/p1-15-nautilus-asirra42.png)

![Montaje de dropbox en segundo plano con vfs-cache-mode writes](./img/T1/p1-16-rclone-mount-dropbox.png)

> *[Pendiente de completar evidencias]*: Añadir capturas de `rclone listremotes`, `rclone lsd gdrive:`, `rclone lsd dropbox:` y `rclone about gdrive:`.

---

## P2. Copiar, comparar y sincronizar (g)

> **Contexto de las pruebas:** Los comandos de verificación, sincronización y `bisync` se han ejecutado entre `gdrive:/par` (origen) y `dropbox:/asir` (destino).

### 1 y 2. Copia inicial y comprobación de integridad (`rclone copy` y `rclone check`)

Se copian los 20 ficheros desde Google Drive a Dropbox y se comprueba la correspondencia entre ambos remotos:

```bash
rclone copy gdrive:/par dropbox:/asir -P
rclone check gdrive:/par dropbox:/asir -P
```

**Comprobación:**
- `Checks: 20 / 20, 100%`
- `0 differences found` / `20 matching files`
- **Observación sobre hashes:** El mensaje `No common hash found - not using a hash for checks` aparece porque Google Drive emplea hashes `MD5`/`SHA-1` mientras que Dropbox utiliza su propio hash propietario (`dropbox`), por lo que `rclone` valida automáticamente la existencia y el tamaño exacto de los 20 ficheros.

![rclone check sin diferencias](./img/T1/p2-01-rclone-check.png)

---

### 3. Sincronización controlada: `--dry-run`, `sync` real y `--backup-dir`

#### 3.1. Simulación previa con `--dry-run -v`

Tras modificar y eliminar ficheros en Google Drive (`gdrive:/par`), se simula la sincronización antes de aplicar cambios reales:

```bash
rclone sync gdrive:/par dropbox:/asir --dry-run -v
```

**Análisis línea a línea de la salida:**
1. `Práctica3.33.odt: Skipped copy as --dry-run is set (size 62.602Ki)`: detecta un fichero nuevo o renombrado en el origen (`gdrive:/par`) que copiaría a Dropbox (`62.602 KiB`), pero no realiza la transferencia al estar en modo simulación.
2. `ospf_bgp.rar: Skipped delete as --dry-run is set (size 63.584Ki)`: detecta que este archivo ya no existe en Drive y lo eliminaría de `dropbox:/asir`, pero lo omite por `--dry-run`.
3. `Práctica3.3_Resuelta_c (1).odt: Skipped delete as --dry-run is set (size 62.602Ki)`: pendiente de borrado en destino al no existir en origen.
4. `ospf_bgp (1).rar: Skipped delete as --dry-run is set (size 63.584Ki)`: pendiente de borrado en destino al no existir en origen.
5. **Resumen (`Checks: 20 / 20`, `Deleted: 3 (files)`, `Transferred: 1 / 1`):** confirma que la ejecución real comprobará 20 ficheros, transferirá 1 archivo (`62.602 KiB`) y borrará 3 en Dropbox.

#### 3.2. Ejecución real y respaldo con `--backup-dir`

Una vez validada la simulación, se lanza el `sync` real y posteriormente se repite tras otro borrado protegiendo los archivos eliminados mediante `--backup-dir`:

```bash
rclone sync gdrive:/par dropbox:/asir -v
rclone sync gdrive:/par dropbox:/asir --backup-dir dropbox:papelera-ra4 -v
```

**Resultado observado:**
- En el `sync` real: `Práctica3.33.odt: Copied (new)` y los 3 archivos sobrantes pasan a `Deleted`.
- En el `sync` con `--backup-dir dropbox:papelera-ra4`: `Práctica3.3_Resuelta_c.odt` muestra `Moved (server-side)` / `Moved into backup dir`, lo que demuestra que Dropbox mueve el archivo eliminado en el propio servidor hacia la carpeta de respaldo `papelera-ra4` sin perderlo ni retransmitirlo por red.

![rclone sync --dry-run, sync real y --backup-dir](./img/T1/p2-02-rclone-sync-dryrun-backup.png)

---

### 4. Sincronización bidireccional (`rclone bisync`)

1. Se inicializan los listados de estado de `bisync` entre ambos remotos con `--resync`:

   ```bash
   rclone bisync gdrive:/par dropbox:/asir --resync -v
   ```
   *(Resultado: `Checks: 17 / 17, 100%`, `Bisync successful`).*

2. Se añade un fichero nuevo en Google Drive (`T1_Tuneles_SSH_AWS_Jose_Vizuete.pdf`, `599.793 KiB`) y se ejecuta `bisync` sin `--resync`:

   ```bash
   rclone bisync gdrive:/par dropbox:/asir -v
   ```
   `rclone` detecta `Path1: 1 changes: 1 new` y ejecuta `Path1 Queue copy to Path2`, copiando el archivo a `dropbox:asir/` y validando los listados (`Bisync successful`).

![rclone bisync --resync y bisync](./img/T1/p2-03-rclone-bisync.png)

> *[Pendiente]*: Crear un fichero nuevo en `Path2` (`dropbox:/asir`) y relanzar `rclone bisync` para documentar también la propagación en sentido inverso (`Path2 -> Path1`).

---

## P3. Limitar el uso (e)

### 1. Prueba de `--bwlimit 512k` frente a `--bwlimit 2M` con fichero > 50 MB

Se sube el fichero `~/kubectl` (**59.024 MiB**) a `gdrive:/par` y se repite su copia hacia Dropbox aplicando dos límites de ancho de banda distintos:

```bash
# Subida previa sin límite a Google Drive
rclone copy ~/kubectl gdrive:/par -P

# Copia con límite de 512 KiB/s
rclone copy gdrive:/par/kubectl dropbox:/asir-p3-512k --bwlimit 512k -P

# Copia con límite de 2 MiB/s
rclone copy gdrive:/par/kubectl dropbox:/asir-p3-2m --bwlimit 2M -P
```

| Prueba | Límite aplicado | Tamaño | Tiempo empleado | Velocidad media (`-P`) |
| --- | --- | --- | --- | --- |
| Subida inicial a `gdrive:/par` | Sin límite | `59.024 MiB` | `5.8s` | `14.756 MiB/s` |
| Copia a `dropbox:/asir-p3-512k` | `--bwlimit 512k` | `59.024 MiB` | `2m0.4s` | `473.049 KiB/s` |
| Copia a `dropbox:/asir-p3-2m` | `--bwlimit 2M` | `59.024 MiB` | `33.8s` | `1.805 MiB/s` |

Se observa cómo `--bwlimit` controla eficazmente el consumo de red: al cuadruplicar el límite de `512k` a `2M`, el tiempo total se reduce de ~2 minutos a 33.8 segundos.

![Pruebas de --bwlimit 512k y 2M](./img/T1/p3-01-bwlimit.png)

---

### 2. Definición y justificación de horario `--bwlimit`

Para no saturar la conexión del aula durante las clases de mañana, se define una tabla horaria en `--bwlimit`:

```bash
rclone copy gdrive:/par dropbox:/asir --bwlimit "08:30,512k 14:45,off" -P
```

- **De 08:30 a 14:45 (horario lectivo del centro):** limita la transferencia a `512 KiB/s` (~4 Mbps) para garantizar que el resto de equipos y servicios del aula mantengan una navegación y latencia fluidas.
- **A partir de las 14:45 hasta las 08:30 del día siguiente (fuera de horario lectivo):** `off` desactiva el límite para aprovechar todo el ancho de banda disponible en copias pesadas o tareas nocturnas.

---

### 3. Prueba de `--transfers 1` frente a `--transfers 8` con ficheros pequeños

Se copian los 18 ficheros pequeños de `gdrive:/par` (`2.662 MiB` en total, excluyendo `kubectl`) variando el número de transferencias simultáneas:

```bash
rclone copy gdrive:/par dropbox:/asir-t1 --exclude kubectl --transfers 1 -P
rclone copy gdrive:/par dropbox:/asir-t8 --exclude kubectl --transfers 8 -P
```

| Prueba | Ficheros | Tamaño total | Tiempo empleado | Velocidad media |
| --- | --- | --- | --- | --- |
| `--transfers 1` | `18 / 18` | `2.662 MiB` | `51.3s` | `74.026 KiB/s` |
| `--transfers 8` | `18 / 18` | `2.662 MiB` | `11.3s` | `302.878 KiB/s` |

**Conclusión:** con ficheros pequeños predomina la latencia de negociación HTTP/API por cada archivo; al pasar de 1 a 8 hilos paralelos (`--transfers 8`), `rclone` solapa peticiones y reduce el tiempo total más de **4.5 veces** (de `51.3s` a `11.3s`).

![Comparativa --transfers 1 vs --transfers 8](./img/T1/p3-02-transfers.png)

---

## P4. Cifrado en la nube (g)

Se crea un remoto de tipo `crypt` llamado `seguro` apuntando a `dropbox:cifrado`, activando el cifrado tanto del contenido como de los nombres de ficheros y directorios (`filename_encryption = standard`, `directory_name_encryption = true`).

A continuación, se copian 3 ficheros a través del remoto cifrado `seguro:` y se compara cómo se ven desde `seguro:` (descifrados al vuelo) frente a `dropbox:cifrado` (cifrados en la nube):

```bash
rclone copy gdrive:/par/1.pka seguro: -P
rclone copy gdrive:/par/http.pcap seguro: -P
rclone copy "gdrive:/par/problemas-ip[1].pdf" seguro: -P

rclone ls seguro:
rclone ls dropbox:cifrado
```

| Fichero original (`rclone ls seguro:`) | Tamaño original | Nombre cifrado en `dropbox:cifrado` | Tamaño cifrado |
| --- | --- | --- | --- |
| `1.pka` | `206185 B` | `gkp706rfqb5p73kgqj0ne19cd4` | `206281 B` |
| `http.pcap` | `8513 B` | `gdorgna3sq07js3drq0q1lgjag` | `8561 B` |
| `problemas-ip[1].pdf` | `94914 B` | `loeb9oe51nc2tqt3lp39tfbrahppddmv9jtclge2fsvl43oj72l0` | `94978 B` |

*(Los ficheros cifrados ocupan unos bytes adicionales debido a la cabecera y metadatos de cifrado NaCl/XSalsa20 de `rclone crypt`.)*

![Copia a remoto seguro: y comparativa ls seguro vs dropbox:cifrado](./img/T1/p4-01-crypt-terminal.png)

En la interfaz web de Dropbox (`cifrado/`), los archivos aparecen con nombres aleatorios ilegibles y contenido cifrado, inaccesibles sin la clave del remoto `seguro:`:

![Vista en Dropbox web de la carpeta cifrada](./img/T1/p4-02-dropbox-web-cifrado.png)

---

## P5. El navegador como cliente (h)

### 1. Publicación mediante HTTP (`rclone serve http`)

Se publica `gdrive:/par` en modo solo lectura con autenticación básica y se accede desde el navegador web:

```bash
rclone serve http gdrive:/par --read-only --addr 0.0.0.0:8080 --user alumno --pass ***
```

![Acceso desde el navegador a rclone serve http](./img/T1/p5-01-serve-http.jpg)

---

### 2. Publicación mediante WebDAV y montaje en gestor de archivos (`rclone serve webdav`)

Se expone `dropbox:/asir` por WebDAV y se monta la unidad de red directamente en el gestor de archivos (*Archivos* / Nautilus) mediante `dav://127.0.0.1:8081`:

```bash
rclone serve webdav dropbox:/asir --addr 127.0.0.1:8081 --user alumno --pass ***
```

![Unidad WebDAV montada en el gestor de archivos](./img/T1/p5-02-serve-webdav.png)

---

### 3. Interfaz gráfica web (`rclone rcd --rc-web-gui`)

Se inicia el demonio de control remoto de `rclone` con su interfaz web oficial en el puerto `5572`:

```bash
rclone rcd --rc-web-gui --rc-user alumno --rc-pass ***
```

![Interfaz Rclone WebUI](./img/T1/p5-03-rc-web-gui.png)

---

### 4. ¿Por qué el navegador ya no puede abrir `ftp://`?

Los navegadores modernos (Chrome/Chromium desde la versión 95 y Firefox desde la 90) **eliminaron el soporte nativo del protocolo `ftp://`** por varios motivos técnicos y de seguridad:

1. **Falta de cifrado por defecto:** el FTP tradicional transmite credenciales y datos en texto plano, siendo vulnerable a interceptación (*sniffing*) y ataques *Man-in-the-Middle*.
2. **Bajo uso y mantenimiento complejo:** la arquitectura de doble conexión (control + datos, modo activo/pasivo) y las diferencias entre listados de servidores hacían costoso mantener el código del cliente FTP dentro del motor del navegador, aumentando la superficie de ataque.
3. **Estandarización sobre HTTPS:** la web actual concentra la transferencia de archivos sobre HTTP/HTTPS (cifrado con TLS), mientras que para FTP/FTPES/SFTP se delegan las conexiones a clientes dedicados como `lftp`, `curl` o FileZilla, o bien se publican los remotos mediante `rclone serve http` / `webdav`.

---

## P6. Automatizar (i)

Se configura un servicio `oneshot` y un temporizador diario (`OnCalendar=daily`, `Persistent=true`) mediante `systemd` de usuario (`~/.config/systemd/user/`), registrando cada ejecución en `~/rclone-backup.log` con `--log-file` y `--log-level=INFO`.

1. **Unidad de servicio (`~/.config/systemd/user/rclone-backup.service`):**

```ini
[Unit]
Description=Copia diaria de Google Drive a Dropbox con rclone

[Service]
Type=oneshot
ExecStart=/usr/bin/rclone copy gdrive:/par dropbox:/asir --log-file=%h/rclone-backup.log --log-level=INFO
```

2. **Unidad temporizador (`~/.config/systemd/user/rclone-backup.timer`):**

```ini
[Unit]
Description=Ejecutar rclone-backup diariamente

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

3. **Activación, prueba manual y verificación del registro:**

```bash
systemctl --user daemon-reload
systemctl --user enable --now rclone-backup.timer
systemctl --user start rclone-backup.service
systemctl --user list-timers
cat ~/rclone-backup.log
```

**Evidencia en el registro (`~/rclone-backup.log`):**
- `2026/12/18 11:03:08 INFO  : kubectl: Copied (new)`
- `Transferred: 59.024 MiB / 59.024 MiB, 100%, 11.805 MiB/s, ETA 0s` (`Checks: 18 / 18`, `Elapsed time: 7.5s`)
- `rclone-backup.timer` activo con próxima ejecución programada (`Sat 2026-12-19 00:00:00 CET`).

![Temporizador systemd y registro rclone-backup.log](./img/T1/p6-01-systemd-timer.png)

---

## Memoria (i)

### Tabla comparativa de comandos (`copy` / `sync` / `move` / `bisync`)

| Comando | Comportamiento | Nivel de riesgo | Medidas de mitigación |
| --- | --- | --- | --- |
| `rclone copy` | Copia ficheros nuevos o modificados de origen a destino. Nunca elimina ficheros en destino. | **Bajo** | Usar `--dry-run` si se quiere evitar sobrescribir archivos modificados. |
| `rclone sync` | Replica exactamente el origen en el destino: copia cambios y **elimina** en destino lo que no exista en origen. | **Alto** | Probar siempre antes con `--dry-run -v` y usar `--backup-dir` para mover borrados a una papelera. |
| `rclone move` | Copia ficheros de origen a destino y **los elimina del origen** una vez verificados. | **Medio-Alto** | Validar previamente con `--dry-run` y verificar integridad antes de borrar. |
| `rclone bisync` | Sincronización bidireccional (`Path1 <-> Path2`): propaga altas, cambios y borrados en ambos sentidos. | **Alto** | Usar `--resync` solo en la inicialización, revisar conflictos y evitar borrados simultáneos sin respaldo. |

### Problemas encontrados y soluciones aplicadas

| Problema encontrado | Causa | Solución aplicada |
| --- | --- | --- |
| `rclone copy` con carpetas vacías devuelve `0 B / 0 B` sin crear directorios | Por defecto `rclone` solo transfiere ficheros y omite directorios vacíos. | Añadir el flag `--create-empty-src-dirs` o crear la ruta con `rclone mkdir`. |
| `rclone check` muestra `No common hash found` entre Drive y Dropbox | Google Drive usa `MD5`/`SHA-1` y Dropbox usa un hash propietario incompatible. | Es un comportamiento esperado; `rclone` valida por existencia y tamaño (se puede usar `--size-only`). |
| `rclone check` reporta `20 files missing` en origen | `check` compara bidireccionalmente y había 20 archivos en `dropbox:/asir` que no estaban en `gdrive:/Asir` sino en `gdrive:/par`. | Especificar la ruta de origen correcta (`gdrive:/par`) o usar `--one-way` si solo se quiere validar un sentido. |
| `rclone sync --dry-run` muestra `There was nothing to transfer` | No se habían aplicado cambios ni borrados previos en el origen (`gdrive:/par`). | Realizar primero las modificaciones/borrados en Drive antes de lanzar `sync --dry-run`. |
