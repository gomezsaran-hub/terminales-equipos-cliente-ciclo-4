# Verificación de ambientes — Pruebas vs. Producción

## 1. Intento controlado de acceso (aislamiento entre ambientes)

### Antes de segmentar
*(Si realizaste la prueba opcional sin segmentación, pega aquí qué ocurrió cuando el usuario `registro` intentó leer o modificar `/opt/registro-prod`; si no, explica el riesgo que existía antes de aplicar `registro-prod` y permisos `0750`.)*

`[COMPLETAR CON LO OBSERVADO ANTES DE SEGMENTAR]`

### Después de segmentar (con `produccion.yml`)
Comandos ejecutados en el Codespace para simular 3 clientes reales en producción e intentar acceder desde el usuario de pruebas (`registro`):

```bash
sudo sqlite3 /opt/registro-prod/registro.db "INSERT INTO visitas (nombre, momento) VALUES ('Marta Gómez','2026-11-24 08:12'), ('Luis Herrera','2026-11-24 09:40'), ('Ana Ríos','2026-11-24 10:05');"
sudo runuser -u registro -- test -r /opt/registro-prod/registro.env && echo "SÍ: pruebas puede leer la clave de producción" || echo "NO: acceso denegado"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "SELECT nombre FROM visitas;"
sudo runuser -u registro -- sqlite3 /opt/registro-prod/registro.db "DELETE FROM visitas;"
sudo sqlite3 /opt/registro-prod/registro.db "SELECT COUNT(*) FROM visitas;"
```

**Salida real obtenida en el Codespace:**

```text
[PEGAR AQUÍ LA SALIDA REAL DEL CODESPACE]
```

**Interpretación:**
- El intento de leer `/opt/registro-prod/registro.env` como `registro` debe responder `NO: acceso denegado` porque la carpeta `/opt/registro-prod` es `0750` (solo entra `registro-prod`) y `registro.env` es `0600`.
- Los intentos de consultar (`SELECT`) y borrar (`DELETE`) en la base de producción deben fallar con `unable to open database file`.
- El conteo final como administrador debe seguir en `3`, demostrando que pruebas no pudo leer ni alterar los datos de producción.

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
[PEGAR AQUÍ LA SALIDA REAL DEL CODESPACE]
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

- **Qué diferencia apareció (o qué observaste al comparar ambos ambientes):**
  `[COMPLETAR CON LA SALIDA O DIFERENCIA OBSERVADA EN TU CODESPACE]`
- **¿La corriges o la aceptas? ¿Por qué?**
  `[COMPLETAR CON TU DECISIÓN Y JUSTIFICACIÓN]`

---

## 4. Decisión sobre el aislamiento (tienda pequeña)

*(Responde aquí con tus palabras: compartiendo un solo servidor con usuarios y permisos separados —como hicimos aquí— vs. pagar dos servidores completamente independientes. Evalúa qué riesgo queda abierto al compartir máquina —por ejemplo, consumo compartido de CPU/disco o un fallo con privilegios de sistema— frente al costo económico y operativo para una tienda pequeña.)*

`[COMPLETAR CON TU DECISIÓN SOBRE CUÁNTO AISLAMIENTO PUEDE PAGAR UNA TIENDA PEQUEÑA]`
