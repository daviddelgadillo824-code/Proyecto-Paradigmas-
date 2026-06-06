# Monitor de Replicación Maestro-Esclavo para MariaDB

## Descripción

Este proyecto implementa un sistema de monitoreo de replicación Maestro-Esclavo utilizando Python y MariaDB.

El sistema permite administrar información desde un nodo Maestro y replicarla hacia un nodo Esclavo, simulando el funcionamiento de arquitecturas de bases de datos distribuidas.

## Características

- Monitoreo del nodo Maestro.
- Monitoreo del nodo Esclavo.
- Sincronización manual Maestro → Esclavo.
- Verificación de integridad de datos.
- Registro de eventos (Logs).
- Simulación de caída del nodo Esclavo.
- Recuperación del nodo Esclavo.
- Dashboard de monitoreo.

## Tecnologías Utilizadas

- Python
- MariaDB 10.11
- Tkinter
- MySQL Connector Python

## Estructura del Proyecto

```
main.py
db.py
monitor.py
database.sql
requirements.txt
README.md
```

## Instalación

Instalar dependencias:

```bash
pip install -r requirements.txt
```

## Configuración de Base de Datos

Ejecutar:

```sql
database.sql
```

para crear las bases de datos:

- maestro
- esclavo

## Funcionalidades

### Nodo Maestro

Permite registrar información.

### Nodo Esclavo

Recibe la información replicada desde el nodo Maestro.

### Sincronización

Replica los registros desde Maestro hacia Esclavo.

### Integridad

Compara los registros de ambos nodos para verificar consistencia.

### Logs

Registra operaciones de sincronización y eventos del sistema.

## Autor

David Martínez Delgadillo