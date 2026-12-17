# ParguelaPlus Reparaciones

## Ejercicio 1. Preparación del entorno y estructura del módulo

Para realizar este ejercicio primero tenemos que crear una carpeta llamada `extra-addons` dentro de la carpeta del proyecto.

Luego tenemos que modificar el compose añadiendo a los volúmenes `- ./extra-addons:/mnt/extra-addons`.

Por último, modificar el archivo `odoo.conf` porque en tenía puesto `addons_path = /mnt/extra-addons_path` y no `addons_path = /mnt/extra-addons`.

### BIND AMOUNT
![muestra los volumenes](capturas/cap1.png)

### SALIDA DE ODOO.CONF
![muestra la salida de odoo.conf](capturas/cap2.png)

### SALIDA LS -L
![muestra la salida con ls -l](capturas/cap3.png)

### MÓDULO INSTALADO
![módulo instalado](capturas/cap4.png)


## Ejercicio 2. Creación del modelo

Para realizar este ejercicio hay que actualizar el módulo.

Luego, entramos en PGAdmin y comprobamos que sale la tabla parguela_reparacion y sus columnas.

Comprobamos lo mismo en Odoo en modo desarrollador. Abrimos `Ajustes` -> `Técnico` -> `Estructura de base de datos` -> `Modelos` y dentro buscamos `parguela.repacion`.

![tabla en pgadmin](capturas/cap5.png)
![ficha de modelo en Odoo](capturas/cap6.png)


## Ejercicio 3. Creación de las pantallas

Para realizar este ejercicio, modificamos el archivo `views.xml` para crear las pantallas dentro del módulo taller.

Una vez modificado, actualizamos el módulo y al buscar `Taller` en `Aplicaciones` sale `ParguelaPlus Reparaciones`. Además, sale en el menú de apliaciones instaladas.

### TALLER
![muestra taller en aplicaciones](capturas/cap7.png)

### TRES REPARACIONES
![muestra las 3 reparaciones](capturas/cap8.png)

### FORMULARIO REP-001
![formulario rep001](capturas/cap9.png)

### REPARACIÓN SIN CLIENTE
![reparación sin cliente](capturas/cap10.png)


## Ejercicio 4. Búsqueda y ciclo del módulo

Para realizar este ejercicio hay que añadir una nueva vista a `views.xml`.

### LISTA FILTRADA POR PENDIENTES Y ESTADO
![lista reparaciones](capturas/cap11.png)

### LISTA FILTRADA POR NÚMERO DE SERIE
![lista reparaciones por num serie](capturas/cap12.png)

### MÓDULO DESINSTALADO
![desinstalación módulo](capturas/cap13.png)
![comprobación desinstalación](capturas/cap14.png)

### TABLA PGADMIN TRAS DESINSTALAR
![tabla en pgadmin](capturas/cap15.png)

### MÓDULO INSTALADO Y REPARACIÓN CREADA
![tabla en pgadmin](capturas/cap16.png)
![tabla en pgadmin](capturas/cap17.png)


## INCIDENCIAS

## Incidencias

| Fecha | Síntoma | Causa | Solución |
|---|---|---|---|
| 17/12/2026 | Odoo no encontraba el módulo `parguela_reparaciones`. | El contenedor no estaba utilizando el archivo de configuración `odoo.conf`. | Se añadió `command: ["odoo", "--config=/etc/odoo/odoo.conf"]` al servicio de Odoo en `docker-compose.yaml` y se recreó el contenedor. |
| 17/12/2026 | Odoo mostraba un error indicando que no existía el campo `presupuesto`. | Los campos `presupuesto` y `en_garantia` estaban fuera de la clase `Reparacion`. | Se corrigió el código en `models/models.py` y se reinició el contenedor de Odoo. |
| 17/12/2026 | Error al cargar los permisos de acceso del modelo. | Las líneas de `ir.model.access.csv` estaban separadas y deben ir en la misma fila. | Se corrigió el contenido del CSV y se actualizó el módulo. |
| 17/12/2026 | La búsqueda por número de serie no encontraba uno de los registros. | El número de serie contenía un espacio adicional (`HW001 -0002`). | Se corrigió el número de serie a `HW001-0002` y se repitió la búsqueda. |


## USO DE IA

Usé ChatGPT para que me ayudara a resolver los errores y crear la tabla de los errores que me fueron surgiendo.