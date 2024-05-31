## Pom.xml
Antes de pasar a las clases principales, hablemos un poco del "pom.xml" al ser un proyecto basado en Maven con el objetivo de poder realizar pruebas unitarias es necesario añadir ciertas dependencias y con respecto al proyecto las que utilice son:   
![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/0e2bf271-9c4c-464b-942a-40873dde359d)   
* Spring: La documentación nos menciona que es una herramienta que hace que el desarrollo de aplicaciones web y microservicios con Spring Framework más rápido e inyectar fácilmente dependencias adicionales.
* JUnit: JUnit es una herramienta para la automatización de las pruebas unitarias, como de integración en los proyectos Software desarrollados en Java.
* Picocli: He visto que algunos programas deciden ocupar Picocli para volver sencillo el método "main", donde los parámetros y opciones de la aplicación son agregados como elementos en arreglo de String que recibe como argumento. Sin embargo, esta dependencia se piensa a futuro cuando sea necesario crear un programa en línea de comando enriquecido.
* JUnit Jupiter: Es la dependencia de JUnit más reciente, es la cual ofrece nuevas anotaciones para las pruebas, mejorando el flujo de las pruebas.   
El porque de esto es que la última versión "5" puede ofrecer funciones que la versión "4", no obstante, la versión 4 brinda más confianza al ser una versión más robusta que ya ha sido probada en varias pruebas. Tal vez en entregas posteriores sea posible migrar completamente a la versión de JUnit Jupiter.

## AddressEntry
![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/a60e6570-e7c1-41da-a359-51b86b7467af)   
No hay mucho que agregar, es la clase a cargo de almacenar los valores, con un constructor encargado de la inicialización. Debido a que es una clase para la serialización es necesario declarar lo siguiente:    
**private static final long serialVersionUID = 84320199408259009L;**     
De ese modo, se aumenta la eficiencia de la JVM ya que de no asignar, la máquina virtual asignará una de manera automática y en la mayoría de casos puede causar un problema en la lectura y escritura de objetos en archivos como fue en mi caso (Ya se encuentra solucionado). Además es una buena práctica definirlo para no tener problemas con cualquier cambio realizado a la clase. Por último, es la sobreescritura del método de impresión puesto que se le da una mejor presentación al usuario y de es modo puede existir una interacción más agradable entre el sistema y el usuario.
![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/4ce595c3-c664-455f-bed1-9091b97ee761)

## AddressBook
Considero que es la clase de mayor valor para el sistema ya que es la encargada de hacer el CRUD de mi lista de contactos adicionalmente es la encargada de verificar que no exista contactos duplicados como la creación de los documentos para la persistencia de los datos. Así que analicemos de manera detallada la clase.
![image](https://github.com/OverNuke/Frias_GarciaProyectoIntegrador/assets/165818424/dc42a47f-8d87-4e07-92c8-8a4505d19a90)
Primero se crea la lista, en este caso se optó por utilizar la biblioteca TreeMap. Me percaté que durante los cursos de programación de hace tiempo, los chicos de semestres superiores suelen utilizar algo llamado "map" para sus trabajos así que revisando un poco sobre las arrayList decidí cambiar la biblioteca para los arraylist por una de "map" ya que las operaciones son más rápidas y son en tiempo real. En este caso, al necesitar imprimir las entradas de forma alfabética fue la opción utilizar la versión de **TreeMap** donde al declarar el valor clave para el mapa este puede organizar de forma jerárquica por medio de los apellidos pero todavía no entremos en detalles.    
* Generación del directorio Contacts, y los archivos AddressLog.dat y Contact.txt *
Con las líneas posterior a la declaración del TreeMap. Podemos ver la creación del "Path" para crear el directorio y los archivos, en dichas líneas, se utilizan clases como Path y System para obtener una dirección universal "user.home" (Las imágenes se muestran al principio de la descripción)...

Prosiguiendo el constructor principal de la clase es el encargado de comprobar la existencia de los archivos y si el archivo ya existe llama al método "loadFileAddressLog" para comprobar datos previos en el archivo.      

![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/407c8baa-4bbd-4dd2-b258-f4a8c22af57d)

Después tenemos "Getter" para las variables de las clases donde son utilizadas en las pruebas unitarias. Seguido de ello aparece el método "addContact" esté utiliza la estructura try & catch (La mayoría de métodos lo utiliza), después comprueba en el mapa los datos ingresados, una vez añadido el contacto se almacena de una vez en el archivo y se crea una impresión en el .txt para la apreciación del usuario.    
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/d21b677e-16bc-460c-b7ea-c9dc8118617a)
El método "saveContact" es el uno de los dos principales a cargo de almacenar los objetos en el archivo. Aquí se comienza a escribir en el archivo "Contact.txt" las entradas entendibles para el usuario, ahora bien realizamos el mismo procedimiento para el archivo "AddressLog.dat" para los objetos y el programa puede almacenarlos y luego cargarlos para la siguiente sesión. Así mismo si el usuario cambie el nombre del archivo ".dat" puede crear una nueva lista o bien utilizar la lista actual y cargar la anterior después. 
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/ad94030d-bda3-4268-9f68-280d1c8e0165)   
Siguiendo los métodos más sencillos son de la clase. A través de operaciones que viene en la biblioteca de "TreeMap" se eliminan el contacto y se busca: con "contactMap.remove(lastName)" se remueven del mapa y con "contactMap.containsKey(lastName)"    
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/57ee1acc-1e0e-487f-b10f-0f89eec4778a)   
Pasa lo mismo con el método para imprimir todos los contactos registrados, únicamente usando el loop se imprimen los registro y en caso de que este se encuentre vacío muestra un mensaje.    
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/af310642-b9fb-4770-9d86-7a2f27c3721e)    
Para terminar se utilizan tres métodos con la misma funcionalidad pero con objetivos diferentes, al comenzar con las pruebas se observó una duplicidad de código. El código se utiliza para cargar los datos desde un archivo generado por la aplicación pero se le ha cambiado el nombre y otro es el iniciador por defecto del "AddressLog.dat"     
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/907c7ed0-71da-4b29-86c1-50e17ddd66af)

## Menu
Esta clase se ha dedicado a la implementación de la estructura encargada de abarcar las operaciones siguientes:
a) Cargar un archivo
b) Agregar contacto
c) Eliminar contacto
d) Buscar contacto
e) Mostrar todos los contactos
f) Salir del programa
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/68a50dc7-4e7f-4e38-870f-d4ee5a1fb88e)   
Para iniciar podemos apreciar la implementación de bibliotecas para el manejo de errores en las entradas (Recordemos que es una de las situaciones más volátiles porque no sabemos como actuar el usuario), para poder leer archivos o entradas. Después con un modelo de ASCII ART mismo que puede mejorar en el post mortem del sistema para aprovechar las dependencias como Spring aplicando un "banner"      
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/c5a61044-f29d-4801-ab9f-4237b18f5c7f)   

En el método displayMenu comienza mostrando algunos mensajes de bienvenida después comienza un loop que imprime el menú cada vez que se termine un ciclo.
En las opciones no existe una explicación tan detallada, debido a que solo son la llamada a los métodos creados en la clase "AddressBook"    
Aquí algunos ejemplos:    
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/ab363ed5-2912-49c4-837d-94d2b348f3b3)    
Además existen algunas declaraciones encargadas de abarcar problemas en las entradas de usuario así como los cierres repentinos "ctrl + d" o ^D    
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/03f4ec02-d4e5-4e43-ae4c-8d6cba62b65f)

## AddressBookApplication  
Es la clase encargada de iniciar la aplicación, haciendo uso de la librería de Spring esta clase permite iniciar el programa con las etiquetas de "SpringBootApplication", luego iniciar con "run" y finalmente se obtiene el bean para la clase "Menu" dando inicio al sistema.     
![image](https://github.com/OverNuke/FriasGarcia_LibretaDirecciones/assets/165818424/dce9ef36-f71d-4b0d-96c6-088f6af1356e)    
