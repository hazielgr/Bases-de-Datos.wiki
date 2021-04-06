**Materia Martes 23/3/2021 y Jueves 25/3/2021**
* Algebra Relacional: operaciones basicas del modelo relacional, peticiones de recuperacion de datos mediante expresiones de algebra relacional. El resultado de una petición es una nueva relacion. Una secuencia de operaciones relaciones se conoce como expresion de algebra relacional. Se usan para CONSULTAR.
* Los operadores se pueden dividir en 2 grupos: Op que pertenecen a la teoria matematica de conjunto y Op especificas del modelo relacional.
* Operaciones que pertenecen a la teoria matematica de conjuntos:
   * UNION: Genera 1 unión de 2 relaciones compatibles (se eliminan duplicados). Genera una relacion que incluye todas las tuplas de ambas tablas, pero sin repeticion.
   * INTERSECTION: Se genera una relacion que incluya las tuplas que están en ambas tablas. Deben ser compatibles.
   * MINUS o SET DIFFERENCE: Genera una relacion que incluye todas las tuplas que estan en una tabla, pero que no estan en la otra tabla, si una tupla esta en ambas tablas no se agrega a la nueva relacion.
   * CARTESIAN PRODUCT: Combina todas las tuplas de un conjunto con las tuplas de otro conjunto, tambien conocido como CROSS PRODUCT O CROSS JOIN.
* Operaciones especificas del modelo relacional:
   * SELECT: se utiliza para seleccionar un subconjunto de tuplas que cumplan cierta condicion. (Simbolo sigma). Operador unario. Filas que cumplen la condicion.
   * PROJECT: selecciona ciertas columnas y descartas otras = particion vertical de las tablas. El resultado no muestra duplicados.
   * RENAME: Permite renombras las columnas en el resultado de las expresiones de algebra relacional.
* Tanto las op teoria mate de conjuntos como op especificas modelo rela se pueden clasificar como binarios o unarias.
* Existen operaciones para hacer resumenes de datos llamadas funciones agregadas.
* El lenguaje SQL se basa en algebra relacional.
