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
python3 -m pip install -r requirements-infra.txt
ansible --version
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

Las aplicaciones se ejecutan con sus respectivos usuarios del sistema, cargando las variables de entorno de cada ambiente. Se inician en segundo plano y guardan sus registros en archivos `app.log`.

- **App de pruebas (puerto `5000`):**

  ```bash
  ansible localhost -b -m shell -a "runuser -u registro -- bash -c 'set -a; source /opt/registro/registro.env; set +a; nohup /opt/registro/.venv/bin/python /opt/registro/app.py >/opt/registro/app.log 2>&1 & echo \$! >/opt/registro/app.pid'"
  ```

- **App de producción (puerto `5001`):**

  ```bash
  ansible localhost -b -m shell -a "runuser -u registro-prod -- bash -c 'set -a; source /opt/registro-prod/registro.env; set +a; nohup /opt/registro-prod/.venv/bin/python /opt/registro-prod/app.py >/opt/registro-prod/app.log 2>&1 & echo \$! >/opt/registro-prod/app.pid'"
  ```

**Comprobar que responden:**

```bash
ansible localhost -b -m shell -a "curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:5000/"
ansible localhost -b -m shell -a "curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:5001/"
```

Ambas deben responder `HTTP 200`.

**Abrir las aplicaciones en el navegador:**

1. En Codespaces, abre la pestaña **Ports**.
2. Selecciona **Forward a Port** y agrega `5000`.
3. Repite el procedimiento para `5001`.
4. Abre la dirección que Codespaces genere para cada puerto.

- Puerto `5000`: pruebas, incluye la visita inicial `Prueba de aprovisionamiento`.
- Puerto `5001`: producción, comienza sin visitas de prueba.
---

### 7. Comprobar el aislamiento entre pruebas y producción

Puedes verificar que el usuario de pruebas (`registro`) **no puede leer las credenciales ni la base de datos de producción**. Ejecuta estas pruebas desde la terminal:

**1. Comprobar que no puede leer las credenciales:**

```bash
ansible localhost -b -m shell -a "runuser -u registro -- test ! -r /opt/registro-prod/registro.env && echo 'Correcto: pruebas no puede leer las credenciales de producción' || echo 'Revisar permisos'"
```

**2. Comprobar que no puede leer la base de datos:**

```bash
ansible localhost -b -m shell -a "runuser -u registro -- test ! -r /opt/registro-prod/registro.db && echo 'Correcto: pruebas no puede leer la base de datos de producción' || echo 'Revisar permisos'"
```

**3. Comprobar que producción comienza sin visitas:**

```bash
ansible localhost -b -m shell -a "runuser -u registro-prod -- sqlite3 /opt/registro-prod/registro.db 'SELECT COUNT(*) FROM visitas;'"
```

El resultado esperado de la tercera prueba es `0`.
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
