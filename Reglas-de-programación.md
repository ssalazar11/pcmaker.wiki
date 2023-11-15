# A continuación estará las reglas definidas para la realización del proyecto:


## Modelos
1. Todos los modelos deben de tener getters y setters para cada elemento que guarde.
2. El nombre del archivo de los modelos debe ser singular y con la primera letra mayuscula.
3. Cualquier alteración de los campos del modelo se deben realizar con una migración nueva.
4. Definir relaciones entre modelos utilizando los métodos de Eloquent (como hasOne, hasMany, belongsTo, etc.).
5. En los modelos se hace la validación de datos.

## Vistas
1. Todas las vistas deben estar hechas en blade.
2. Todas las variables en la vista deben ser obtenidas usando los getters del modelo.
3. Toda vista debe extender de layouts.app
4. No debe de haber codigo que sea diferente al lenguaje de las plantillas de blade.
5. Las vistas no deben de tener nada de logica. Esto se realiza en los controladores.

## Controlador
1. Todo controlador debe de estar relaciondo con una ruta.
2. Seguir el principio de responsabilidad única; cada controlador debe manejar solamente una área específica de la aplicación.
3. Se debe usar getters y setters en los controladores.

## Rutas
1. Toda ruta debe tener un controlador.
2. Toda ruta debe tener un nombre asignado.
3. Las rutas de api deben estar en api.php y no en web.php
4. Para todo lo relacionado con la pagina de admin se debe de aplicar el middleware de autenticación.
