## Generar factura de la orden en PDF: 
Se implementa en el arhivo MyAccountController se hace desde la linea numero 21 hasta la 35. en las vistas de myaccount se crean dos archivos para visualizar mejor los detalles de la orden. 
Toco por consola ejecutar los siguientes comandos:
`composer require barryvdh/laravel-dompdf `
`php artisan vendor:publish --provider="Barryvdh\DomPDF\ServiceProvider"`