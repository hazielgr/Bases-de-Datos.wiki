**Materia Martes 2 de marzo**
* Trabajo en grupo Modelo ER

**Materia Jueves 4 de marzo**

* Entity type: Entidad
* Entity Sets (Extension): Conjunto de entidades o instancias del entity type.
* Nuevo símbolo de relacion: Rombo -> define relacion entre atributos de entity type.
* Conjunto de relaciones: relacion matematica(producto cartesiano) entre entity sets de cada entity type. Cada relacion de instancia ir es una asociación de entidades donde la asociación incluye exactamente una entidad de cada entity type.
* El grado de una relacion esta definida por la cantidad o numero de entity types que participen. Si tiene un grado de 2 (dos entity types) se llama binary y una de grado 3 es llamado ternery.
* Role name: Ayuda a explicar lo que significa una relacion.
* Recursive relationship: Una misma entidad participa mas de una vez en una relacion.
* Se pueden distinguir 2 restricciones: Cardinality radio y Participation.
* Cardinality radio: Especifica el numero máximo de relaciones en la que una entidad puede participar
* Participation: especifica cuando la existencia de una entidad depende de la relacion a otra entidad. Existen 2: Total -> debe especificarse la relacion obligatoriamente. Parcial -> pueden existir instancias que no estén relacionados.
* Los tipos de relacion tambien pueden tener atributos, similares a los entity types.
* Cuando la relacion es 1:1 se puede poner en cualquiera de la entidades, pero si e relacion 1:N solo se puede poner del lado de la entidad N.
* Weak entity types: entity type que no tiene atributos llave, siempre esta asociada a una entidad fuerte, total participation constraint. Se representa con dos rectangulos (uno dentro del otro).
* Se unan nombres en singular para los entity types porque el nombre aplica para cada entidad individual.
* Por convencion las entity type y las relationship type se escriben en mayuscula. Los atributos únicamente la primera letra va en mayúscula.
