**Materia Martes 16 de Marzo**

*Modelo Relacional de Datos*
* Introducido por Ted Codd 1970. Usa un concepto matemático.
* RM (Relational Model): Representa a la base de datos como una coleccion de relaciones. Cada relacion es una tabla de valores o algun record de archivos. Una fila de una relacion equivcale a un hecho, entidad o relacion del mundo real.
* Una fila es llamada una tupla
* Encabezado de una columna se conoce como un atributo
* Una tabla es llamada una relacion.
* Dominio: es un conjunto de valores atomicos, para cada datatype o formato es especificado por cada dominio.
* Relacion: esta coompuesto por un nombre de relacion y una serie de atributos(encabezado de columna).
* Las tuplas no tienen un orden especifico (forma en la que se almacena las tuplas en la base de datos), pero si existe un orden para los atributos de cada tupla.
* Existen 3 tipos de restricciones
   * Restricciones inherentes basadas en el modelo o restricciones implicitas: Restringen los valores considerando la definición del modelo. Ejemplo: en una relacion no se pueden tener tuplas duplicadas.
   * Restricciones semanticas o basadas en la aplicacion o regla de negocio: restricciones que reflejan la complejidad de las reglas de negocio. 
    Restricciones explicitas o basadas en el esquema: restricciones que son definidas en la creacion del esquema. Existen diferentes tipos:
      * Domain constrains
      * Restricciones de llave y restricciones en valores nulos.
* El primary key no se le permiten nulos para que no existan duplicados.





