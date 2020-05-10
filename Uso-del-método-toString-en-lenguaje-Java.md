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

** @Override**

 public String toString() {

   return "(" + x + "," + y + ")";

 }

## Con esta redefinición el segmento de código

   Coordenada c = new Coordenada(1,2);

   System.out.println("Coord: " + c);

* produciría la salida:

   Coord:(1,2)