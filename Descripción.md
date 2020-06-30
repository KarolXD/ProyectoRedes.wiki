Descripción del proyecto:
Este proyecto tiene como fin crear un servidor FTP, en el lenguaje de programación java, y gestor de base: Mysql
con el fin de simular la transferencia de archivos, mediante sockets, usando el  modelo cliente-Servidor.

La Corporación Límite Infinito es una multinacional dedicada a la venta de productos
básicos de alimentación y cuenta con una cadena de supermercados en Costa Rica, Chile,
Japón, Holanda y Canadá. Las oficinas centrales de la empresa se encuentran en Berlín,
Alemania. Por lo que sus ejecutivos deben desplazarse frecuentemente a diferentes países y
la dirección general está preocupada por mantener respaldos de los datos de cada usuario.
Por lo que el departamento de desarrollo debe implementar un sistema para realizar copias
automáticas de los archivos de los usuarios, y los últimos cambios que se realizan a los
archivos.
Teniendo en consideración lo anterior, el responsable de desarrollo le asigna la tarea
de programación a su equipo de trabajo y le pide puntualmente:


1. Programar un servidor y un cliente FTP. El proceso del servidor se ejecuta de forma
continua y cada vez que un cliente establece una petición de transferencia de archivo
se crea un socket que se lanza en un thread independiente. Tanto el servidor como el
cliente FTP deben tener una interfaz sencilla para la configuración de parámetros y la
carga de archivos (investigar sobre herramientas en el mercado). El servidor debe
administrar n usuarios y almacenar los archivos de cada uno en una carpeta individual.
La carpeta de cada usuario esta asociada a este y se puede acceder haciendo uso de la
interfaz del cliente FTP. Adicionalmente, el cliente FTP debe tener la capacidad de
enviar al servidor y recibir archivos de este (primer entregable).

2. Modificar el servidor y el cliente FTP para realizar la transferencia de archivos de
forma encriptada (segundo entregable). 
3. Modificar el cliente FTP para que sea un proceso que apunte a una carpeta fija en el
equipo del usuario y que dicho proceso se ejecute de forma permanente como un
servicio. Adicionalmente, el proceso debe estar verificando de forma constante los
archivos que han cambiado en dicha carpeta y realizar la transferencia automática al
servidor (segundo entregable).


Objetivos

General:
Aplicar nuestros  conocimientos en la creación de un Servidor FTP, con el fin de obtener un resultado positivo,
esto se logrará mediante una investigación exhastiva

Específicos:
Demostrar nuestros conocimientos para la realización de un Servidor FTP
Usar nuestros  conocimientos en la implementación de sockets
Investigar sobre transferencias de archivos mediante java
