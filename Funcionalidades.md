## Generar factura de la orden en PDF: 
Se implementa en el archivo MyAccountController se hace desde la linea numero 21 hasta la 35. en las vistas de myaccount se crean dos archivos para visualizar mejor los detalles de la orden. 
Toco por consola ejecutar los siguientes comandos:
`composer require barryvdh/laravel-dompdf `
`php artisan vendor:publish --provider="Barryvdh\DomPDF\ServiceProvider"`

## Ordenar los productos de menor a mayor por precio:
Esta funcionalidad se implementa en el archivo productController desde la linea 21 a la 22. Tambien se añadio un boton en la linea 30 del archivo index.blade.php en la carpeta product para activar el filtrado de los productos.