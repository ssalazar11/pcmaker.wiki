Para mantener todos los archivos del proyecto con la misma estetica y de forma organizada vamos a usar Laravel Pint.

## ¿Que es laravel Pint?

Laravel Pint es una herramienta de formato de codigo para aplicaciones PHP pero esta construido especificamente para seguir las convecciones de estilo de Laravel.
Al usar Laravel Pint en el proyecto, esta herramienta se va a encargar de revisar todos los archivos PHP del proyecto y estilizarlos según las convicciones de Laravel.
## Pasos para usar Laravel Pint
Para ejecutar los comandos se deben ejecutar en una terminal que esta en la carpeta root del proyecto.

1. Primero debemos instalar Laravel Pint usando el gestor de dependencias Composer.
`composer require laravel/pint --dev`

2. Para ejecutar Laravel Pint debemos de ejecutar la siguiente linea en la terminal:
`./vendor/bin/pint`

Despues de ejecutar la instruccion anterior, todo el proyecto estará estilizado y organizado según las convicciones de Laravel.