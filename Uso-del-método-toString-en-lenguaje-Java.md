# metodo toString
Su principal uso es convertir a String (es decir, a una cadena de texto) cualquier objeto Java. No obstante, hay varias cosas que tienes que se debe tener en cuenta.

## Se encuentra definido en la clase Object como:

   public class Object {

      ...

      public String toString() {

        return ...;

      }

      ...

   }

## Es utilizado por el sistema cuando se concatena un objeto con un string, por ejemplo:

 println("Valor coordenada:" + c);

* por defecto retorna un string con el nombre de la clase y la dirección de memoria que ocupa el objeto

## Una redefinición útil del método toString para la clase Coordenada podría ser:
El @Override hace uso de la sintaxis de comentarios en Java. Esta oración le permite al compilador de Java saber que deseas anular un método existente de una clase primaria,  este solo funciona para funciones publicas y protejidas.

**@Override**

   public String toString() {

     return "(" + x + "," + y + ")";

   }

## Con esta redefinición el segmento de código

   Coordenada c = new Coordenada(1,2);

   System.out.println("Coord: " + c);

* produciría la salida:

   Coord:(1,2)

## También existe un método toString para los arrays
* Definido en java.util.Arrays:

     int[] a = {4,30,-5,0,23,-7};

     System.out.println("a:" + Arrays.toString(a));
    
     // muestra "a:[4, 30, -5, 0, 23, -7]"

* En java.util.Arrays existen más métodos para trabajar con
arrays: sort, fill, copyOf, equals, …

## **Bibliografía**

* Aldea, M., González, M., & López, P. Métodos de Programación.
* Berenguer, M. C. (2019a, marzo 22). Aprende a utilizar el método toString() en Java. Recuperado de https://javautodidacta.es/metodo-tostring-java/