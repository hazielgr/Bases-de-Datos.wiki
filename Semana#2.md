**Materia Martes 23 de Febrero**
* Ventajas del DBMS: va de la mano con el DBA, provee estructuras de almacenamiento y técnicas de búsquedas eficientes, nos permite generar backup y recovery, controla redundancia y restringe el acceso. También provee interfaces para múltiples usuarios y que la información almacenada sea persistente.

* Data Model -> Colección de conceptos que se pueden usar para describir la estructura de una base de datos.
* Data Abstraction - > Suprimir detalles de la organización y almacenamiento de la data.

*Categorías de modelos de datos*
* High-level(Conceptual): conceptos relacionados a la manera en que los usuarios perciben la data
* Low-level(Physical): conceptos que describen detalles sobre como la data es almacenada.
* Representacional: ?

*Esquemas*
* Database Schema: Es la descripción de la base de datos.
* Schema diagram: representación visual del esquema, muestra aspecto del esquema como tipo de dato, ítems que se almacenan y llaves

*Database State*
* Database State o Snapshot: Status de la data en la base de datos en un momento particular
* Empty State: únicamente el esquema de la base de datos.
* Initial State: cuando la base de datos es rellenada o cargada con la data inicial, información inicial para poder usar la base de datos.
* Valid State: estado en el que se satisface la estructura y la restricción especificada en el esquema.
* Cada vez que se ejecute una accion o antes de ella el DBMS revisa si la base de datos se encuentra en un estado valido.

*Lenguajes*
* DDL(Data definition language): usados por el DBA y disenadores para definir esquemas.
* SDL( Storage definition language): usado para especificar el esquema interno.
* VDL(View definition language): usado para especificar la vista de los usuarios y sus mapeos al esquema conceptual.
* DML(Data manipulation language: usado para manipular la base de datos(operaciones como insertion, retrieval, deletion, modification).

*Tipos de arquitectura*
* Centralized DBMS architecture
* Basic Client/Server architectures
* Three*tier and n-tier architecture for web-applications.

*Clasificacion del DBMS*
* Data Model; relacional, objeto, network, jerarquía.
* Number of user: single-user system, multiuser systems.
* Number of sities: centralized, distributed.

