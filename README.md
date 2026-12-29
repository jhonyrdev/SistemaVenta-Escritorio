# SistemaVenta - Escritorio

## Descripción

Aplicación de escritorio para gestionar las operaciones de una tienda. Incluye módulos para clientes, productos, proveedores, usuarios y ventas; también permite generar boletas PDF y exportar tablas a Excel.

## Arquitectura de software

El proyecto organiza la aplicación en capas con un patrón MVC complementado por DAO:

- **Vista (`Vista`)**: ventanas y formularios de la interfaz gráfica construidos con Java Swing.
- **Controlador (`Controller`)**: coordina las acciones de la interfaz con las operaciones de negocio y actualización de datos.
- **Modelo (`Model`)**: entidades del dominio, como `Cliente`, `Producto`, `Venta` y `Usuario`.
- **Acceso a datos (`DAO`)**: consultas y operaciones CRUD mediante JDBC.
- **Configuración (`config`)**: punto de entrada de la aplicación y conexión con MySQL.
- **Utilidades (`utils`)**: generación de boletas PDF, exportación a Excel y funciones auxiliares de interfaz.

Flujo general: la Vista solicita una acción al Controlador, que utiliza los DAO para leer o modificar datos en MySQL y devuelve los resultados a la interfaz.

## Estructura de carpetas

```text
.
├── lib/                 # Dependencias Java empaquetadas como JAR
├── nbproject/           # Configuración del proyecto de NetBeans y Ant
├── src/
│   ├── Controller/      # Controladores de los módulos
│   ├── DAO/             # Acceso a datos y consultas SQL
│   ├── Model/           # Entidades del dominio
│   ├── Vista/           # Ventanas y formularios Swing
│   ├── config/          # Inicio y conexión a la base de datos
│   ├── img/             # Imágenes e iconos de la interfaz
│   └── utils/           # Exportación, generación de documentos y auxiliares
├── test/                # Fuentes de pruebas
├── build.xml            # Tareas de construcción de Ant
├── manifest.mf          # Manifiesto del JAR
└── SistemaVenta.iml     # Configuración del módulo de IntelliJ IDEA
```

## Stack tecnológico

- **Lenguaje:** Java 21.
- **Interfaz de escritorio:** Java Swing y AbsoluteLayout.
- **Base de datos:** MySQL, mediante JDBC y MySQL Connector/J.
- **Construcción:** Apache Ant; configuración del proyecto compatible con NetBeans.
- **Bibliotecas destacadas:** iText para PDF, Apache POI para Excel, jBCrypt para hashing de contraseñas, JCalendar para controles de fecha y JFreeChart para gráficos.

## Ejecución

### Requisitos

- JDK 21.
- Apache Ant, o NetBeans con soporte para proyectos Java/Ant.
- Acceso a una base de datos MySQL compatible con la configuración de conexión de la aplicación.

### Ejecutar desde NetBeans

1. Abre el proyecto seleccionando la carpeta raíz que contiene `build.xml`.
2. Espera a que NetBeans cargue las dependencias declaradas en `lib/`.
3. Ejecuta el proyecto con **Run Project** (F6).

### Ejecutar desde la terminal

Desde la carpeta raíz del proyecto:

```bash
ant run
```

Para generar el JAR de distribución:

```bash
ant jar
java -jar dist/SistemaVenta.jar
```

La aplicación requiere que la conexión configurada en `src/config/Conexion.java` sea válida y que el servidor MySQL esté disponible.
