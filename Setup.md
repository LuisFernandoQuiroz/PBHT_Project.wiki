# Instalacion
### Ambiente de desarrollo
- El ambiente de desarrollo utilizado para crear y modificar el programa es Eclipse IDE for Enterprise and Web Developers encontrado [aqui](https://www.eclipse.org/downloads/packages/release/2024-03/r/eclipse-ide-enterprise-java-and-web-developers).
- Java 17 encontrado [aqui](https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html).
- Apache Tomcat 10.1 encontrado [aqui](https://tomcat.apache.org/download-10.cgi).
- MySQL encontrado [aqui](https://dev.mysql.com/downloads/mysql/).
- MySQL Connector/J encontrado [aqui](https://dev.mysql.com/downloads/connector/j/).


### Pruebas e Implementacion
Una vez instalado siguiendo las instrucciones dentro de los diversos instaladores de software simplemente se abre Eclipse IDE y se va a importar los archivos directamente o mediante el archivo .war del proyecto.

Para incorporar Apache Tomcat simplemente se siguen las instrucciones en [este video](https://www.youtube.com/watch?v=TBlVBoyVByg).


# Configuracion
### Configuracion del producto
Accedido desde el repositorio el producto debe ser anadido al ambiente de desarrollo mediante la incorporacion del repositorio a Eclipse IDE o anadir los archivos del producto directamente a la carpeta de proyectos.

Si se desea saber como importar un archivo .war dentro del ambiente de desarrollo se pueden seguir los pasos de [este video](https://www.youtube.com/watch?v=GBKzjMwQMoQ).


### Configuracion de los requerimientos
Los elementos son intuitivos de implementar o han sido detallados solo queda por mencionar un error que podria surgir solo cuando esta siendo usado el producto. Se puede tener la situacion donde aparezca el siguiente error en la consola:
> java.lang.ClassNotFoundException: com.mysql.cj.jdbc.Driver

Este error es causado por no implementar el .jar de Connector/J al Build Path y Deployment Assembly del producto. Simplemente, en Eclipse IDE: 
> Click derecho en la carpeta del proyecto 'PBHT_Project' > Build Path > Configure Build Path... > Java Build Path > Modulepath > Add External JARs... > Selecciona el JAR de Connector/J > Apply and close

Si el error persiste:
> Click derecho en la carpeta del proyecto 'PBHT_Project' > Build Path > Configure Build Path... > Deployment Assembly > Add... > Archives from files system > Add... > Selecciona el JAR de Connector/J > Finish > Apply and close

Una vez realizado cierre cualquier instancia de Tomcat que este corriendo el programa e inicielo de nuevo mediante:
> Click derecho en la carpeta del proyecto > Run as... > Run on Server > Servidor que desee utilizar > Anadir a configurado si es requerido > Finish