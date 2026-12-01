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

### Verificación final — `provisionar.yml` completo (con `.venv` y `registro.db`)

- **1.ª corrida (`ansible-playbook provisionar.yml`):**
  `[PEGAR AQUÍ EL PLAY RECAP REAL DEL CODESPACE]`
- **2.ª corrida (`ansible-playbook provisionar.yml`):**
  `[PEGAR AQUÍ EL PLAY RECAP REAL DEL CODESPACE — debe mostrar changed=0 failed=0]`
- **Sin `REGISTRO_CLAVE` (`env -u REGISTRO_CLAVE ansible-playbook provisionar.yml`):**
  `[COMPLETAR CON LO OBSERVADO EN CODESPACE]`

### Verificación final — `produccion.yml` (ambiente segmentado)

- **1.ª corrida (`ansible-playbook produccion.yml`):**
  `[PEGAR AQUÍ EL PLAY RECAP REAL DEL CODESPACE]`
- **2.ª corrida (`ansible-playbook produccion.yml`):**
  `[PEGAR AQUÍ EL PLAY RECAP REAL DEL CODESPACE — debe mostrar changed=0 failed=0]`
- **Con clave repetida (`REGISTRO_CLAVE_PROD="$REGISTRO_CLAVE" ansible-playbook produccion.yml`):**
  `[COMPLETAR CON LO OBSERVADO EN CODESPACE — debe detenerse en el assert]`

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
   - Borrar una clave en un commit nuevo no la elimina del historial anterior porque Git guarda cada instantánea pasada; si una clave real llegara a subirse, debe rotarse de inmediato.
   - En la revisión del historial se detectó el commit `66526d6` (rama `integrar-taller-s7`), que agregó temporalmente una línea de prueba en `README.md` y fue eliminada en el commit siguiente `0b49466`. En la versión actual (`HEAD`), `git grep -n "REGISTRO_CLAVE=" HEAD` no contiene credenciales reales.
   - **Verificación en Codespace (`git grep -n "REGISTRO_CLAVE=" HEAD`):** `[PEGAR SALIDA REAL DEL CODESPACE]`

---

## Uso de IA

### Qué le pedí a la IA (resumen por archivo)
- `provisionar.yml`: completar la creación idempotente del ambiente virtual `.venv`, la instalación de `requirements.txt` y la inicialización idempotente de `registro.db` con una visita de verificación.
- `app.py`: leer el puerto desde la variable de entorno `REGISTRO_PUERTO` (`5000` por defecto) para poder levantar pruebas y producción sin conflicto.
- `produccion.yml`: crear el playbook de producción segmentado en el mismo servidor a partir de `provisionar.yml`.
- `PROVISION.md`, `VERIFICACION_AMBIENTES.md` y `README.md`: estructurar la documentación de alcance, datos sensibles, verificación de ambientes e instrucciones desde cero.

### Qué cambié o rechacé de lo que propuso
- `[COMPLETAR: indica qué ajustaste, qué preguntaste para entender o qué descartaste]`

### Qué verifiqué yo en un Codespace nuevo
- `[COMPLETAR: qué comandos ejecutaste tú en un Codespace limpio, qué salidas obtuviste y cómo comprobaste que ambas apps funcionan y están aisladas]`
