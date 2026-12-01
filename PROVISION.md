# Registro de provisión — Fase 3

## Punto de partida

- `provisionar.yml` describe como estado el servidor de pruebas (`/opt/registro`, usuario `registro`, ambiente virtual `.venv`, base SQLite con una sola visita de verificación sin duplicados, `registro.env` en `0600` con `no_log: true`).
- `produccion.yml` parte de la estructura de `provisionar.yml` y la adapta para un ambiente de producción segmentado en el mismo servidor (`/opt/registro-prod` en `0750`, usuario `registro-prod`, puerto `5001`, clave propia `REGISTRO_CLAVE_PROD` y base de datos vacía sin datos de prueba).

---

## Verificación de idempotencia

### 27-oct · primer playbook (3 tareas)

Nota: Las pruebas se realizaron sobre un servidor que ya había sido aprovisionado previamente con la versión ampliada del playbook.

1.ª corrida:(PLAY RECAP **************************************************************** localhost : ok=4 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0)

2.ª corrida:(PLAY RECAP **************************************************************** localhost : ok=4 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0)

Resultado: En ambas ejecuciones las tres tareas encontraron los recursos existentes y no realizaron cambios. El resumen incluye también `Gathering Facts`, por eso muestra cuatro actividades.

### 27-oct · playbook con condiciones 1, 3, 5, 6
1.ª corrida: (PLAY RECAP ****************************************************************
localhost : ok=9 changed=7 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0)
2.ª corrida: (PLAY RECAP ****************************************************************
localhost : ok=9 changed=0 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0)

### Romper algo a propósito
Borré `/opt/registro/registro.env` a mano y corrí el playbook: (localhost : ok=9 changed=1 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0)

## La visita de verificación

Qué pasó en dos corridas: Al ejecutar dos veces el mismo comando `INSERT` en SQLite, la primera consulta mostró 1 visita y la segunda mostró 2 visitas. Esto demuestra que se insertó un registro nuevo en cada ejecución.

Por qué pasa: Ansible no sabe qué hace un comando suelto; la tarea `command` vuelve a ejecutar la instrucción sin comprobar si el registro ya existe.

Cómo creo que se podría evitar (idea, no código): Consultar primero cuántas visitas de verificación existen y agregar una nueva solamente si no hay ninguna. También se podría utilizar una estrategia que identifique cada visita de forma única para evitar duplicados.

### Verificación de idempotencia — clave desde el secreto (taller del 17-nov)

1.ª corrida: changed=7 failed=0

2.ª corrida: changed=0 failed=0

Sin la clave (env -u): se detuvo en la tarea "La clave del servidor de pruebas está en el entorno"

cat de registro.env sin sudo: Permission denied

Rotación con read -s: changed=1

### Verificación final — `provisionar.yml` completo

- **1.ª corrida (`ansible-playbook provisionar.yml`):**
  `ok=16 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0`
- **2.ª corrida (`ansible-playbook provisionar.yml`):**
  `ok=16 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0`
- **Sin `REGISTRO_CLAVE` (`env -u REGISTRO_CLAVE ansible-playbook provisionar.yml`):**
  La ejecución se detuvo en la tarea de validación de la clave. Resultado: `changed=0 failed=1`. La prueba confirmó que el playbook no continúa cuando falta el secreto.

### Verificación final — `produccion.yml` (ambiente segmentado)

- **1.ª corrida (`ansible-playbook produccion.yml`):**
  `ok=14 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0`
- **2.ª corrida (`ansible-playbook produccion.yml`):**
  `ok=14 changed=0 unreachable=0 failed=0 skipped=1 rescued=0 ignored=0`
- **Con clave repetida (`REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml`):**
  La ejecución se detuvo en la validación que exige una clave de producción distinta de la de pruebas. Resultado: `changed=0 failed=1`.
---

## Tabla de alcance (qué doy por hecho del ambiente)

| Aspecto | Qué doy por hecho antes de correr los playbooks | Qué garantiza este kit (Ansible) | Qué queda fuera de alcance |
|---|---|---|---|
| Sistema operativo | Ubuntu 24 / Linux (probado en GitHub Codespaces) | Instala paquetes de sistema necesarios (`sqlite3`, `python3-venv`) | Otros sistemas operativos (Windows, macOS) |
| Privilegios | Usuario con permisos `sudo` (`become: true`) | Crea usuarios de sistema dedicados (`registro`, `registro-prod`) | Administración de cuentas personales o SSH del servidor |
| Python | `python3` disponible en el sistema | Crea `.venv` aislado e instala dependencias fijadas (`requirements.txt`) | Compilar versiones personalizadas de Python |
| Red | Acceso a internet para `apt` y `pip` (PyPI) | Descarga paquetes declarados con versiones fijadas | Instalación completamente offline sin caché previa |
| Secretos | `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` definidos en el entorno antes de ejecutar | Verifica su existencia/diferencia y los escribe en `registro.env` (`0600`, `no_log: true`) | Gestores externos de secretos (Vault, KMS) o rotación automática |
| Servicio web | Se ejecuta manualmente en puertos locales (`5000` y `5001`) | Configura `registro.env`, puertos distintos y bases de datos separadas | Servidor WSGI de producción (Gunicorn), HTTPS/TLS, reverse proxy (Nginx), backups externos o firewall de red |

---

## Tratamiento de datos sensibles

1. **Sin credenciales en el código:** ninguna clave real se guarda en `app.py`, `provisionar.yml`, `produccion.yml`, `README.md` ni en scripts.
2. **Inyección desde el entorno:** las claves llegan exclusivamente por variables de entorno (`REGISTRO_CLAVE` para pruebas y `REGISTRO_CLAVE_PROD` para producción), configuradas como *Codespaces secrets* o ingresadas en la sesión con `read -s`.
3. **Validación segura (`assert` + `quiet: true`):** ambos playbooks detienen la ejecución si falta la clave correspondiente; `produccion.yml` exige además que `REGISTRO_CLAVE_PROD` sea distinta de `REGISTRO_CLAVE`.
4. **Protección al escribir y en disco:**
   - Las tareas que escriben `registro.env` usan `no_log: true` para que Ansible no imprima la clave en pantalla ni en registros.
   - `/opt/registro/registro.env` y `/opt/registro-prod/registro.env` quedan con permisos `0600` (solo lectura y escritura para su dueño).
   - En producción, `/opt/registro-prod` tiene permisos `0750` para impedir que otros usuarios del sistema (como `registro`) entren a ver o leer sus archivos.
5. **Inspección sin exposición:** `inspeccionar.sh` reemplaza el valor de la clave por `********` antes de imprimir `registro.env`.
6. **Revisión del historial de Git:**
   - Durante la revisión se detectó que el commit `66526d6` (`Cambio de clave`), publicado en el repositorio público, contenía una clave real dentro de `README.md`. Aunque el commit siguiente (`0b49466`, `Delete CLAVE`) eliminó la línea del documento, la credencial permaneció en el historial de Git.
   - Como medida correctiva, la clave expuesta fue reemplazada por una nueva. Posteriormente se configuraron las credenciales mediante los *Codespaces Secrets*: `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD`, evitando escribir sus valores directamente en los archivos del proyecto.
   - Se realizó una reescritura del historial con `git-filter-repo`, retirando las versiones históricas de `README.md` y restaurando su versión actual, sin la credencial expuesta. Se actualizaron mediante `--force-with-lease` las ramas `main` e `integrar-taller-s7` del repositorio personal.
   - **Limitación encontrada:** el Pull Request #1 (`Integrar taller S7`), que fue fusionado antes de la limpieza, todavía muestra referencias a los commits originales, incluidos `66526d6` y `0b49466`. Por tanto, la limpieza de las ramas activas no garantiza la eliminación de todas las referencias históricas almacenadas por GitHub.
   - **Aprendizaje:** eliminar una credencial de un archivo no basta para protegerla. Cuando una clave real se expone, debe reemplazarse inmediatamente y deben revisarse tanto el historial del repositorio como las referencias publicadas.

---

## Uso de IA

### Qué le pedí a la IA (resumen por archivo)
- `provisionar.yml`: completar la creación idempotente del ambiente virtual `.venv`, la instalación de `requirements.txt` y la inicialización idempotente de `registro.db` con una visita de verificación.
- `app.py`: leer el puerto desde la variable de entorno `REGISTRO_PUERTO` (`5000` por defecto) para poder levantar pruebas y producción sin conflicto.
- `produccion.yml`: crear el playbook de producción segmentado en el mismo servidor a partir de `provisionar.yml`.
- `PROVISION.md`, `VERIFICACION_AMBIENTES.md` y `README.md`: estructurar la documentación de alcance, datos sensibles, verificación de ambientes e instrucciones desde cero.

### Qué cambié o rechacé de lo que propuso

- No acepté las propuestas sin comprobarlas. Cuando no entendía dónde debía realizar un cambio, pedí instrucciones paso a paso y revisé el archivo antes de modificarlo.
- Ajusté `produccion.yml` para comprobar la existencia de la tabla de visitas en SQLite y no solamente la existencia del archivo de base de datos. Esto permitió evitar que una base de datos vacía se considerara correctamente inicializada.
- Revisé la protección de las claves y utilicé variables de entorno y Codespaces Secrets en lugar de escribir credenciales reales en los archivos.
- Ajusté `inspeccionar.sh` para ocultar el valor de la clave al mostrar la configuración.
- Revisé los resultados de las pruebas y corregí la documentación para que reflejara las salidas reales obtenidas.

### Qué verifiqué personalmente en Codespace

- Ejecuté dos veces `ansible-playbook provisionar.yml` y comprobé que la segunda ejecución no produjo cambios (`changed=0`).
- Ejecuté dos veces `ansible-playbook produccion.yml` y comprobé también su idempotencia (`changed=0`).
- Ejecuté la prueba sin `REGISTRO_CLAVE` y comprobé que el playbook de pruebas se detuviera por falta del secreto.
- Probé utilizar la misma clave para pruebas y producción y comprobé que la validación de `produccion.yml` rechazara esa configuración.
- Revisé los permisos de los archivos de configuración, la separación de usuarios y directorios, las bases de datos y la salida protegida de `inspeccionar.sh`.
- Comprobé las ramas y el historial de Git después de la reescritura y confirmé que las ramas `main` e `integrar-taller-s7` se actualizaron en mi repositorio personal.
- Identifiqué que el Pull Request fusionado todavía conserva referencias a los commits originales y documenté esta limitación.
