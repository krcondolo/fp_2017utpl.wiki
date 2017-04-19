La clase Scanner está disponible a partir de Java 5 y facilita la lectura de datos en los programas Java.

![](http://www.java-made-easy.com/image-files/inputserror.jpg)

Para poder hacer el uso de Scanner debemos seguir estos pasos:

1. ESCRIBIR EL IMPORT
   Lo escribiremos de la siguiente forma:

   import java.util.Scanner;

2. OBJETO SCANNER 
    Debemos escribir un objeto de clase Scanner asociado con el dispositivo de entrada, en mi caso es el teclado:
    
    Scanner sc = new Scanner(System.in)
    
    Ahora ya podemos leer datos en Java.

Ejemplo de lectura por teclado de un número entero:

int n;

System.out.print("Introduzca un número entero: ");

n = sc.nextInt();

Ejemplo de lectura de un número de tipo double:

double x;

System.out.print("Introduzca número de tipo double: ");

x = sc.nextDouble();


Podemos concluir diciendo que el Scanner nos ayuda a leer datos de entrada que son introducidos por teclado, esta función es muy importante ya que nos ayudará a realizar ejercicios y resolver problemas con mayor facilidad.