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

### Métodos definidos para el acceso a la bd
Actualmente hay 3 métodos que se utilizan para acceder a la bd:
##### Leer registros (SELECT)

*`public ResultSet getRecords(String query)` este método se utiliza para consultas básicas que NO requieran de parametros especiales, es decir: SELECT * FROM usuarios ó SELECT id from roles. Consultas donde no haya un WHERE.

*`public ResultSet getRecords(String query, String[] params)` este método deben usarlo para consultas (SELECT) dónde sí necesiten pasar parámetros especiales, es decir consultas donde necesiten usar WHERE.

Como pueden ver ambos métodos se llaman iguales, a eso le dicen "method overloading", pueden llamarlos sin problema, java no les va a marcar error siempre y cuando pasen al menos la query como parametro.


#### Insertar/Eliminar/Actualizar registros
*`public int updateRecord(String query, String[] params)` cuando requieran hacer INSERT, UPDATE o DELETE, este es el que deben usar.

#### Ejemplos
`String[] params` guarda los parametros que tendrá la consulta, por ejemplo:
```java
JDBCConnection conn = new JDBCConnection();
String query = "SELECT nombre_rol FROM roles WHERE id=?";
String[] params = {"1"};
conn.getRecords(query, params); // getRecords se encarga de convertir el 1 a entero.
```
Un ejemplo sacado del registro de usuarios:
```java
String createUserSQL ="INSERT "
			+ "INTO usuarios(num_documento,primer_nombre,primer_apellido,password,email,id_rol) "
			+ "VALUES(?,?,?,?,?,?)";
			
String[] userParams = {
			Integer.toString(cedula),
			primerNombre,
			primerApellido,
			password,
			email,
			Integer.toString(getIdRol(rol))
			};
conn.updateRecord(createUserSQL, userParams);
```