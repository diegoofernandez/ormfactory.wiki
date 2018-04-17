# Pasos para usar ormfactory
1. Descargar el proyecto.
2. Colocar la carpeta general 'ormfactory' dentro de localhost o servidor. 
3. Indicar en 'config_db.json' los valores de: conexión y creación de base de datos, creación de tablas. 
4. Ir al navegador e indicar la siguiente ruta: localhost/ormfactory/creator-update/InitORM.php 
5. Copiar la carpeta generada 'Entitys' y moverla al directorio de nuestro proyecto. 
6. Para hacer uso de cada entidad simplemente tenemos que llamar al script 'load.php' de la siguiente manera: require_once 'Entitys/requeriments/load.php';
7. *Recordar que a los setters y getters se los accede de la siguiente manera: getNombreCampo() y setNombreCampo()

## Funciones extras en cada entidad:

`getAll()`

Nos devolverá todos los datos de la entidad instanciada. 

`deleteAll()`

CUIDADO: eliminará la fila completa de la tabla. 

## Crear nuevo objeto con la entidad: 
`$objDemo = new MyEntity("data1", "data2", etc.);`

## Instanciar la entidad con un dato ya existente en la base de datos:

`$objDemo = new MyEntity();`<br>
`$objDemo->recoveryAll($data);`

El parámetro que recibe la función 'recoveryAll' es el **id** de la fila que queramos recuperar.

## Última consideración importante: 
Todas las tablas deben llevar el campo 'id' y el mismo debe llamarse por supuesto 'id'. No es necesario que el mismo sea auto incrementa-ble. 