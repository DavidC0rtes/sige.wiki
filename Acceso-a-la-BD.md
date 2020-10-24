# ¿Cómo se maneja el acceso a la base de datos?

Para poder conectarse a la base de datos se utiliza la clase `JDBCConnection.java` dentro de `bd`. Para que la conexión sea exitosa debe haber un archivo llamado `db.properties`, allí deben estar los parametros obligatorios que necesita JDBC para realizar la conexión, independientemente si se tiene la bd en localhost o en algún lugar remoto.

### Estructura del archivo:
```
DB_HOST=url_acceso
DB_USER=nombre_del_usuario
DB_NAME=nombre_de_la_bd
USER_PASSWORD=contraseña_usuario
```
Ojo el archivo debe estar dentro de `bd`