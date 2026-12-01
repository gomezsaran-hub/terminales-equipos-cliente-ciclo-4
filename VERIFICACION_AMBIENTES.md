# Verificación de ambientes — Pruebas vs. Producción

## 1. Intento controlado de acceso (aislamiento entre ambientes)

### Antes de segmentar

No se realizó la prueba opcional antes de segmentar. Sin separar los usuarios y los permisos, existía el riesgo de que el usuario de pruebas pudiera acceder a archivos o datos de producción.

### Después de segmentar (con `produccion.yml`)

Se realizó una prueba controlada en GitHub Codespaces. Un script cambió al usuario del sistema `registro` para comprobar si podía acceder a los archivos de producción.

**Salida real obtenida:**

```text
Usuario de prueba: registro
CORRECTO: acceso a registro.env denegado
CORRECTO: acceso a la base de datos denegado: unable to open database file
```

**Verificación de integridad de producción:**

Se ejecutó la consulta `SELECT COUNT(*)` sobre la base de datos de producción. El resultado fue:

```text
0
```

**Interpretación:**

- El usuario `registro` no pudo leer el archivo de configuración de producción.
- Tampoco pudo abrir la base de datos de producción.
- La consulta posterior confirmó que producción continuaba con cero registros.
- La separación de usuarios, directorios y permisos impidió el acceso desde el ambiente de pruebas.
- No se realizó una operación DELETE desde el usuario de pruebas, porque no pudo abrir la base de datos.

---

## 2. Equivalencia entre pruebas y producción (Factor X — Twelve-Factor App)

Para que una prueba exitosa en el ambiente de pruebas sea confiable antes de pasar a producción, ambos ambientes deben ser equivalentes en código, dependencias, intérprete, esquema de base de datos y zona horaria.

Comandos ejecutados en el Codespace para comparar ambos ambientes:

```bash
echo "== Versiones de Python"
sudo /opt/registro/.venv/bin/python --version
sudo /opt/registro-prod/.venv/bin/python --version

echo "== Diferencias en dependencias (pip freeze)"
diff <(sudo /opt/registro/.venv/bin/python -m pip freeze | sort) <(sudo /opt/registro-prod/.venv/bin/python -m pip freeze | sort) && echo "IGUALES"

echo "== Diferencias en esquema SQLite"
diff <(sudo sqlite3 /opt/registro/registro.db ".schema") <(sudo sqlite3 /opt/registro-prod/registro.db ".schema") && echo "IGUALES"

echo "== Zona horaria configurada"
sudo grep "^TZ=" /opt/registro/registro.env
sudo grep "^TZ=" /opt/registro-prod/registro.env
```

**Salida real obtenida en el Codespace:**

```text
===== VERSIONES DE PYTHON =====
Python 3.12.3
Python 3.12.3

===== DEPENDENCIAS =====
DEPENDENCIAS IGUALES

===== ESQUEMA DE LAS BASES DE DATOS =====
ESQUEMAS IGUALES

===== ZONA HORARIA =====
TZ=America/Bogota
TZ=America/Bogota

===== COMPARACIÓN DE CÓDIGO =====
app.py: IGUALES
crear_db.py: IGUALES

===== CANTIDAD DE REGISTROS =====
Pruebas: 1
Producción: 0

===== PERMISOS DE LOS DIRECTORIOS =====
755 registro:registro /opt/registro
750 registro-prod:registro-prod /opt/registro-prod
```

### Qué debe ser igual y qué debe ser distinto

| Elemento | ¿Igual o distinto? | Por qué |
|---|---|---|
| Código (`app.py`, `crear_db.py`) | **Igual** | Lo que se prueba es exactamente lo mismo que corre en producción. |
| Python y dependencias (`requirements.txt`) | **Igual** | Evita errores por cambios de versión entre ambientes. |
| Esquema de la base de datos | **Igual** | Garantiza que las consultas SQL funcionen igual en ambos. |
| Zona horaria (`TZ=America/Bogota`) | **Igual** | Evita desfases de hora al registrar visitas. |
| Usuario del sistema (`registro` vs `registro-prod`) | **Distinto** | Aísla permisos para que un fallo en pruebas no afecte producción. |
| Carpeta y permisos (`/opt/registro` `0755` vs `/opt/registro-prod` `0750`) | **Distinto** | Bloquea el acceso de otros usuarios a los archivos de producción. |
| Clave (`REGISTRO_CLAVE` vs `REGISTRO_CLAVE_PROD`) | **Distinto** | Si se compromete la clave de pruebas, la de producción sigue segura. |
| Puerto (`5000` vs `5001`) | **Distinto** | Permite correr ambas apps en el mismo servidor sin chocar. |
| Datos de la base | **Distinto** | Pruebas tiene visita de verificación; producción inicia vacía y solo guarda datos reales. |

---

## 3. Diferencia no prevista

- **Qué diferencia apareció:** Durante la configuración de producción se encontró que el archivo `registro.db` podía existir, pero estar vacío y sin la tabla `visitas`. Esto ocurría porque la tarea original utilizaba `creates`, que solo comprobaba si existía el archivo y no si contenía la estructura de la base de datos.
- **¿La corriges o la aceptas? ¿Por qué?** Se corrigió `produccion.yml` para comprobar si existe la tabla `visitas` y ejecutar `crear_db.py` únicamente cuando hace falta. Después se ejecutó el playbook dos veces y la segunda ejecución terminó con `changed=0`, lo que confirmó la idempotencia. También se comprobó que el esquema de pruebas y producción fuera igual.

---

## 4. Decisión sobre el aislamiento (tienda pequeña)

Considero que para una tienda pequeña es conveniente comenzar utilizando un solo servidor con los ambientes de pruebas y producción separados mediante usuarios, directorios, permisos y claves diferentes. Esta alternativa permite reducir los costos económicos y facilita la administración sin dejar de proteger la información de producción.

Sin embargo, compartir el servidor implica que ambos ambientes utilizan los mismos recursos, como memoria, CPU y disco. Además, un fallo de seguridad que afecte al sistema operativo o a un usuario con privilegios de administrador podría comprometer los dos ambientes.

Por esta razón, mantendría la separación que implementamos y realizaría copias de seguridad periódicas. Si la tienda crece, maneja información más sensible o necesita mayor disponibilidad, consideraría utilizar servidores independientes para aumentar el aislamiento.

Esta decisión representa un equilibrio entre seguridad, costos y capacidad de administración para un negocio pequeño.
