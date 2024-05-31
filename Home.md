# Welcome to the FriasGarcia_ProyectoIntegrador wiki!


## Sección A

### Descripción general:
El sistema presentado es una libreta de direcciones que a través de cuatro clases principales, donde, "AddressEntry" representa la clase dedicada a guardar los datos del contacto en un objeto, seguido de la clase "AddressBook" para la implementación de todos los métodos para la lista de los contactos así pues de crear un archivo en la carpeta del usuario o bien cargar los contacto. Segundo las dos clases para la interfaz, la clase "Menu" es la encargada de dar la bienvenida al programa así como solicitar los campos de entrada y presentar los contactos que solicite el usuario, y por último la clase "AddressBookApplication" que es la encargada de iniciar el program en la línea de comandos. Existen pruebas unitarias para las clases del paquete "address_data" mientras que para el paquete de "address" se llevaron a cabo compilaciones para probar el funcionamiento correcto de las cases en especial para la serialización de los datos ya pueden surgir problemas como la duplicidad de código, errores en la lectura o escritura del archivo, la manera en que se abre o crea el archivo, etcétera...

### A.1) Estado del sistema
Actualmente el sistema es capaz de añadir, eliminar, buscar, mostrar los contactos dentro de la lista. En el arranque de la aplicación es posible apreciar una bienvenida y en ella se muestran las opciones disponibles.
![Captura de pantalla 2024-05-26 215904](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/9d0fbd35-7aa5-476d-b1e4-b23d46e5e147)

Sin embargo, las limitaciones del programa surgen cuando el usuario decide ingresar un parámetro y este es incorrecto el programa en vez de solicitar que el usuario ingrese nuevamente ese valor, termina la acción y retorna al menú principal. Considero que el programa reacciona bastante bien al proceso de ingresar datos y la lectura de los mismos aunque me gustaría seguir probando este tipo de situaciones ya que las I/O son las más impredecibles.
![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/b71aeeb7-2f51-449b-9d9d-a70d482af362)

Adicional a esto, el programa solo puede leer archivos generados por el mismo. Los archivos generados son de dos tipos y todo comienza con la generación del directorio "Contacts"
![Captura de pantalla 2024-05-26 221740](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/a39b223e-c06a-4ac5-b8ad-dd101981fa58)
A partir de ello, se generan dos archivos: 1- "AddressLog.dat" es el archivo encargado de almacenar todos los objetos necesarios para la persistencia de los datos. 2- "Contact.txt" es el archivo para la presentación agradable para la vista del usuario y este presenta la lista creada a partir del archivo creado.
![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/708f75ea-30e2-42e3-8673-5a2d4b6f37ed)

## A.2) Lista de clases

Como se menciona anteriormente el sistema cuenta con 4 clases principales, además de contar con dos clases dedicadas a las pruebas del directorio "address_data"

![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/a09c737e-d5a9-4ea5-a85d-dbcc2157063f)

En la siguiente página se explicará a fondo la estructura y el por qué de ciertas bibliotecas.
