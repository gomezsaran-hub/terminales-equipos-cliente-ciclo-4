# Registro de Visitas

Aplicación web en Flask para registrar visitantes. Guarda un nombre y la fecha y hora en que se registró (`America/Bogota`), y muestra la lista en una página web.

---

## Cómo reconstruir los dos ambientes desde cero

Estas instrucciones están pensadas para cualquier persona que abra el proyecto en un **GitHub Codespace nuevo (Ubuntu 24, Python 3.12)** y quiera levantar tanto el servidor de **pruebas** como el de **producción** en el mismo equipo, sin secretos en el código.

### 1. Requisitos previos
- Sistema Linux con permisos `sudo` (probado en GitHub Codespaces / Ubuntu 24).
- Python 3.12+ instalado y acceso a internet para descargar paquetes (`apt` y `pip`).

### 2. Definir las claves secretas (una para pruebas y otra distinta para producción)
La aplicación nunca guarda claves en archivos del repositorio. Debes definir **dos claves distintas** en tus variables de entorno antes de correr Ansible:

- **Opción recomendada (Codespaces Secrets):** en GitHub ve a *Settings → Codespaces → Codespaces secrets*, crea `REGISTRO_CLAVE` y `REGISTRO_CLAVE_PROD` con valores diferentes, y abre un Codespace nuevo.
- **Opción en la terminal actual** (sin que queden en el historial de comandos):
  ```bash
  read -s -p "Clave de pruebas: " REGISTRO_CLAVE && echo && export REGISTRO_CLAVE
  read -s -p "Clave de producción (distinta): " REGISTRO_CLAVE_PROD && echo && export REGISTRO_CLAVE_PROD
  ```

Verifica que ambas quedaron cargadas (sin imprimir sus valores):
```bash
echo "Pruebas: ${REGISTRO_CLAVE:+definida}"
echo "Producción: ${REGISTRO_CLAVE_PROD:+definida}"
```

### 3. Instalar Ansible (versión fijada)
```bash
pip install -r requirements-infra.txt
export PATH="$HOME/.local/bin:$PATH"
ansible-playbook --version
```

### 4. Montar el servidor de pruebas (`provisionar.yml`)
Ejecuta el playbook dos veces seguidas para construir el ambiente y comprobar que es idempotente:
```bash
ansible-playbook provisionar.yml
ansible-playbook provisionar.yml
```
- **Qué debes ver en la 2.ª corrida:** `changed=0` y `failed=0` en el `PLAY RECAP`.
- Para inspeccionar el estado del servidor de pruebas sin mostrar la clave:
  ```bash
  bash inspeccionar.sh
  ```

### 5. Montar el servidor de producción (`produccion.yml`)
Ejecuta el playbook de producción dos veces seguidas:
```bash
ansible-playbook produccion.yml
ansible-playbook produccion.yml
```
- **Qué debes ver en la 2.ª corrida:** `changed=0` y `failed=0` en el `PLAY RECAP`.
- Producción queda aislado con el usuario `registro-prod`, carpeta `/opt/registro-prod` (`0750`), puerto `5001` y base de datos vacía (sin visita de prueba).

### 6. Arrancar las dos aplicaciones
Cada aplicación se ejecuta con su propio usuario de sistema y cargando su propio `registro.env`:

- **App de pruebas (puerto `5000`) — Terminal 1:**
  ```bash
  sudo runuser -u registro -- bash -c 'set -a; . /opt/registro/registro.env; set +a; cd /opt/registro; exec .venv/bin/python app.py'
  ```
- **App de producción (puerto `5001`) — Terminal 2:**
  ```bash
  sudo runuser -u registro-prod -- bash -c 'set -a; . /opt/registro-prod/registro.env; set +a; cd /opt/registro-prod; exec .venv/bin/python app.py'
  ```

En el Codespace, abre la pestaña **Ports**:
- Puerto **5000** → ambiente de **pruebas** (incluye la visita inicial `'Prueba de aprovisionamiento'`).
- Puerto **5001** → ambiente de **producción** (inicia vacío).

### 7. Comprobar el aislamiento entre pruebas y producción
Puedes verificar que el usuario de pruebas (`registro`) **no** puede leer la clave ni la base de datos de producción:
```bash
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ puede leer" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```
Debes ver `NO: acceso denegado` en el primer comando y `Error: unable to open database file` en el segundo.

---

## Ejecución local rápida (solo desarrollo, Fase 2)

Si solo quieres probar la aplicación en tu carpeta de trabajo sin provisionar `/opt` con Ansible:

```bash
bash instalar.sh
bash verificar.sh
export REGISTRO_CLAVE=tu_clave
bash arrancar.sh
```

Después abre `http://127.0.0.1:5000`.

## Notas

- Zona horaria configurada: `America/Bogota`.
- Si cambias la clave de alguno de los ambientes, actualiza la variable de entorno correspondiente y vuelve a ejecutar su playbook para rotar `registro.env`.
