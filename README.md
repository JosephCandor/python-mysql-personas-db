# 🗄️ Conexión a Base de Datos con Python y MySQL

Ejercicios prácticos de la sección **Conexión a Base de Datos** del curso de Python.  
Cubre la conexión de Python con MySQL, operaciones CRUD y el patrón DAO para gestión de datos.

---

## 📁 Estructura del proyecto

```
PersonasDB/
├── zona_fit_db/
│   ├── cliente.py
│   ├── cliente_dao.py
│   ├── conexion.py
│   └── zona_fit_app.py
├── actualizar_persona.py
├── eliminar_persona.py
├── insertar_personas.py
└── select_personas.py
```

---

## 📄 Descripción de archivos

| Archivo | Descripción |
|---|---|
| `zona_fit_db/cliente.py` | Clase Cliente con sus atributos |
| `zona_fit_db/cliente_dao.py` | Patrón DAO para operaciones CRUD de clientes |
| `zona_fit_db/conexion.py` | Configuración de conexión a MySQL |
| `zona_fit_db/zona_fit_app.py` | Aplicación principal del sistema Zona Fit |
| `actualizar_persona.py` | Actualiza registros en la base de datos con UPDATE |
| `eliminar_persona.py` | Elimina registros de la base de datos con DELETE |
| `insertar_personas.py` | Inserta nuevos registros con INSERT |
| `select_personas.py` | Consulta registros de la base de datos con SELECT |

---

## 🧠 Temas cubiertos

- Conexión de Python a MySQL con `mysql-connector-python`
- Operaciones CRUD: SELECT, INSERT, UPDATE, DELETE
- Patrón DAO (Data Access Object)
- Manejo de cursores y commits
- Integración de POO con base de datos
- Proyecto completo: sistema de gestión Zona Fit

---

## 🚀 Cómo ejecutar

Asegúrate de tener **Python 3** y **MySQL** instalados. Instala el conector:

```bash
pip install mysql-connector-python
```

Configura tus credenciales en `zona_fit_db/conexion.py` y ejecuta:

```bash
python zona_fit_db/zona_fit_app.py
python select_personas.py
```

---

## 📌 Requisitos

- Python 3.x
- MySQL Server
- mysql-connector-python

---

## ⚠️ Nota de seguridad

El archivo `conexion.py` contiene credenciales de base de datos.  
**No compartas tus credenciales reales.** Usa variables de entorno en proyectos de producción.

---

## 📝 Notas

Este proyecto forma parte de un curso de programación en Python.  
Es el primer acercamiento a la conexión de Python con bases de datos relacionales.