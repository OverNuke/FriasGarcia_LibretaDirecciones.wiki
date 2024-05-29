### Pom.xml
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
El método "saveContact" 
