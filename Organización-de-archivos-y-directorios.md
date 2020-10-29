* `src/` Código fuente de la aplicación
* `src/user/` Funcionalidades del módulo de usuarios
* `src/bd/` Funcionalidades del módulo de acceso a la bd
* `src/activos/` Funcionalidades del módulo de gestión de activos
* `src/finance/` Funcionalidades del módulo de finanzas         
--------------------------

* `test/` Pruebas unitarias de cada módulo
* `test/<modulo a probar>` Pruebas unitarias de un módulo en específico

Dentro de cada paquete se agrupan las funcionalidades, por ejemplo dentro de `src/user` se tendría una carpeta para los registros, otra para los login, otra para la consulta de usuarios, etc. Así con todos los demás módulos.

A todo esto la estructura global del proyecto se ve así:
```
sige/
    src/
        user/
            xyz/
        bd/
           etc/
        activos/
        finance/
   test/
       user/
       bd/
       activos/
       finance/
```