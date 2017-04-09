# INSTALACIÓN DE JAVA Y PHYTON:

## INSTALACIÓN DE JAVA EN WINDOWS:

Previamente a instalar Java en Windows debemos tener en cuenta unos **Requisitos mínimos**, que son los siguientes:
* Windows 10 (8u51 y superiores)
* Windows 8.x (escritorio)
* Windows 7 SP1
* Windows Vista SP2
* Windows Server 2008 R2 SP1 (64 bits)
* Windows Server 2012 y 2012 R2 (64 bits)
* RAM: 128 MB
* Espacio en disco: 124 MB para JRE; 2 MB para Java Update
* Procesador: Mínimo Pentium 2 a 266 MHz
* Exploradores: Internet Explorer 9 y superior, Firefox

Una vez que hayamos revisado los requisitos y verificar que los cumplimos podemos comenzar con la instalación.
Seguiremos los siguientes **pasos**:
1. Nos dirigimos a la página de descarga manual que se encuentra en el siguiente link: https://www.java.com/es/download/manual.jsp, una vez allí daremos click en "windows en línea"
2. Procederemos a darle en "Ejecutar" o en "Guardar" según nuestra preferencia
3. Ahora aparecerá el proceso de instalación y debemos dar en instalar para seguir:
     
![](https://www.java.com/ga/images/es/java_welcome.jpg) 

4. Comenzará la descarga y una vez termine, la instalación habrá llegado a su fin.

    ![](https://www.java.com/ga/images/es/java_finish.jpg)

* NOTA: quizá deba reiniciar (cerrar y abrir) su navegador para habilitar la instalación de Java en su navegador.

## INSTALACIÓN DE JAVA EN LINUX/GNU:

Tal como lo hicimos anteriormente, lo primero que haremos será revisar los **requisitos** mínimos que se necesitan para LINUX/GNU:

* Oracle Linux 5.5+
* Oracle Linux 6.x (32 bits), 6.x (64 bits)3
* Oracle Linux 7.x (64 bits)3 (7u67 y superiores)
* Red Hat Enterprise Linux 5.5+, 6.x (32 bits), 6.x (64 bits)3
* Red Hat Enterprise Linux 7.x (64 bits)3 (7u67 y superiores)
* Suse Linux Enterprise Server 10 SP2, 11.x
* Suse Linux Enterprise Server 12.x (7u75 y superiores)
* Ubuntu Linux 10.04 y superiores
* Exploradores: Firefox 3.6 y posterior 

El procedimiento a diferencia de Windows será mediante un archivo binario de almacenamiento conocido como (.tar.gz)
Seguiremos estos pasos:

* Iremos al siguiente link https://www.java.com/es/download/linux_manual.jsp y daremos en "descargar"
* Aceptamos el acuerdo de licencia para descargar el archivo

Una vez que descarguemos el archivo seguiremos estos pasos:

1. Cambie al directorio en el que desee efectuar la instalación. Escriba:
2. cd nombre_ruta_acceso_directorio
3. Por ejemplo, para instalar el software en el directorio /usr/java, escriba:
4. cd /usr/java/
5. Mueva el archivo binario de almacenamiento .tar.gz al directorio actual.
6. Desempaquete el tarball e instale Java tar zxvf jre-8u73-linux-x64.tar.gz
7. Los archivos de Java se instalan en un directorio denominado jre1.8.0_73 en el directorio actual.
8. En este ejemplo, se ha instalado en el directorio /usr/java/jre1.8.0_73.
9. Una vez finalizada la instalación se mostrará la palabra Terminado.
10. Suprima el archivo .tar.gz si desea ahorrar espacio en el disco.

# PHYTON EN WINDOWS:

![](http://i.imgur.com/tftn0NM.jpg)

Para Phyton existen dos versiones, Phyton 2 y Phyton 3.

Es recomendable descargar Phyton 2 ya que lleva más tiempo y por ende existen mayor número de librerías que podremos usar.

Seguiremos estos pasos:

*  Nos dirigimos a este link  python.org/releases.
*  Una vez allí descargaremos la versión  ‘Windows X86-64 MSI Installer’.
*  Una vez descargado hacemos doble click en el instalador y acpetamos las condiciones del instalador.
*  Cuando ya haya acabado la instalación, Phyton ya debería estar funcionando en nuestro sistema.

Una vez instalado, nos vamos a encontrar con tres maneras de usar Python:

1. Python Shell - la consola de Python, la cual nos permite ejecutar comandos línea por línea
2. IDLE GUI - una aplicación que nos permite escribir scripts más complejos para luego ejecutarlos 1e manera sencilla.
3. Editor de texto - cualquier editor de texto que corra en tu sistema operativo te permitirá escribir un script. Luego lo guardarás con la extensión .py y lo ejecutarás desde el Shell.

# PHYTON EN LINUX

Lo más probable es que ya tengamos instalado phyton entonces solo debemos verificar que versión tenemos. Para esto abrimos una consola y tipeamos lo siguiente:
* $ python3 --version
Python 3.4.2

* Si no tienes Python instalado o si quieres una versión diferente, puedes instalarlo como sigue:

* Ubuntu

* Tipea este comando en tu consola:

* sudo apt-get install python3.4
* Fedora

* Usa este comando en tu consola:

* sudo yum install python3.4
* openSUSE

* Usa este comando en tu consola:

* sudo zypper install python3