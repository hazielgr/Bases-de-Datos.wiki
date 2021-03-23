**Materia Martes 16 de Marzo y Materia Jueves 18 de Marzo**

*Modelo Relacional de Datos*
* Introducido por Ted Codd 1970. Usa un concepto matemático.
* RM (Relational Model): Representa a la base de datos como una colección de relaciones. Cada relacion es una tabla de valores o algún record de archivos. Una fila de una relacion equivcale a un hecho, entidad o relacion del mundo real.
* El grado de una relacion es la cantidad de atributos o cantidad de encabezados de columna.
* Una fila es llamada una tupla
* Encabezado de una columna se conoce como un atributo
* Una tabla es llamada una relacion.
* Dominio: es un conjunto de valores atomicos, para cada datatype o formato es especificado por cada dominio.
* Relacion: esta coompuesto por un nombre de relacion y una serie de atributos(encabezado de columna).
* Las tuplas no tienen un orden especifico (forma en la que se almacena las tuplas en la base de datos), pero si existe un orden para los atributos de cada tupla.
* Existen 3 tipos de restricciones
   * Restricciones inherentes basadas en el modelo o restricciones implicitas: Restringen los valores considerando la definición del modelo. Ejemplo: en una relacion no se pueden tener tuplas duplicadas.
   * Restricciones semanticas o basadas en la aplicacion o regla de negocio: restricciones que reflejan la complejidad de las reglas de negocio. 
    Restricciones explicitas o basadas en el esquema: restricciones que son definidas en la creacion del esquema y a traves del lenguaje DDL. Existen diferentes tipos:
      * Domain constrains : especifica el valor que cada atributo puede tener a partir del dominio
      * Restricciones de llave y restricciones en valores nulos: todos los elementos de un set se diferencian en algo. No existen 2 tuplas completamente iguales. Sk (superKey) especifica una restriccion que no permite duplicados. Toda relacion debe tener al menos un superKey. Tambien existe unicamente key el cual es un conjunto del superkey por lo tanto tambien garantiza que no hay duplicado pero se diferencia en que en el key ya no se pueden eliminar atributos (si se quita ya no se puede cumplir con la restriccion de no duplicados es decir un minimal superkey).
      * Restricciones de integridad: No permiten valores Null en key 
      * Integridad referencial y llaves foraneas: mantienen una restriccion entre relaciones entre 2 tuplas para mantener consistencia. No duplicados
* Al primary key no se le permiten nulos para que no existan duplicados.




