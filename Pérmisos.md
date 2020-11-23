# Pérmisos
Los permisos para acceder a las vistas se añadieron de forma muy sencilla. Como todos los usuarios entran al dashboard una vez inician sesión lo que se hace es pasarle al constructor de Dashboard un objeto de la clase User que contiene información del usuario que ha iniciado sesión, incluyendo su rol. En base a este rol con simples ifs se añaden o no los paneles al menú lateral del dashboard.

### Ejemplo
```java
if (usuario.getIdRol() == 1) {
       panelMenu.add(itemListaUsuarios);
   }
```