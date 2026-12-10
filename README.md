# Mini_DBeaver

## Desarrollador / Integrante
* **Victor Manuel Pech Brito**

## Acerca de la Aplicación
Cliente ligero de bases de datos construido en **Java** con interfaz gráfica **JavaFX**, estructurado estrictamente bajo el patrón **Modelo-Vista-Controlador (MVC)**. El sistema establece un túnel seguro mediante **SSH** hacia un servidor remoto **MariaDB**, lista las tablas disponibles en la base de datos `its5a`, permite descargar una réplica local en **SQLite** (`local_db.db`) y ofrece un entorno para realizar consultas y operaciones **CRUD** sobre los registros almacenados localmente.

## Arquitectura MVC
* **Capa Modelo (`model`):**
  * `SSHTunnelServicio`: Administra la sesión SSH y el reenvío de puertos locales hacia el servidor remoto.
  * `RemotoDbServicio`: Gestiona la conexión JDBC con MariaDB y la extracción del listado de tablas.
  * `LocalDbServicio`: Replica esquemas y datos hacia SQLite y ejecuta sentencias SQL locales.
* **Capa Vista (`resources/.../mini_dbeaver`):**
  * `LoginVista.fxml`: Pantalla de autenticación para credenciales SSH y MariaDB.
  * `TablasVista.fxml`: Selector de tablas remotas para su descarga local.
  * `CrudVista.fxml`: Tabla de visualización de datos y consola de comandos SQL.
  * `estilos.css`: Definición visual en modo oscuro para los componentes JavaFX.
* **Capa Controlador (`controllers`):**
  * `LoginController`, `TablasController` y `CrudController`: Manejan la interacción del usuario y delegan las operaciones de red/disco a hilos secundarios mediante `ExecutorService`.

## Credenciales de Acceso (Entorno de Pruebas)
* **Servidor SSH:**
  * **Host:** `fi.jcaguilar.dev`
  * **Usuario:** `patito`
  * **Contraseña:** `FdI-its-5a$$`
* **Base de Datos MariaDB:**
  * **Host:** `localhost`
  * **Esquema:** `its5a`
  * **Usuario:** `becario`
  * **Contraseña:** `FdI-its-5a`

## Evidencias de Ejecución
En el directorio `Screenshots/` se encuentran las capturas de pantalla que muestran el flujo completo de conexión, descarga de tablas y ejecución de consultas CRUD en SQLite.
