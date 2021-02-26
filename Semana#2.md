**Materia Martes 23 de Febrero**
* Ventajas del DBMS: va de la mano con el DBA, provee estructuras de almacenamiento y técnicas de búsquedas eficientes, nos permite generar backup y recovery, controla redundancia y restringe el acceso. También provee interfaces para múltiples usuarios y que la información almacenada sea persistente.

* Data Model -> Colección de conceptos que se pueden usar para describir la estructura de una base de datos.
* Data Abstraction - > Suprimir detalles de la organización y almacenamiento de la data.

*Categorías de modelos de datos*
* High-level(Conceptual): conceptos relacionados a la manera en que los usuarios perciben la data
* Low-level(Physical): conceptos que describen detalles sobre como la data es almacenada.
* Representacional: Nivel intermedio se incluyen conceptos de como se almacena la data, pero pueden ser entendidos por usuarios.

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
* Data Model: relacional, objeto, network, jerarquía.
* Number of user: single-user system, multiuser systems.
* Number of sities: centralized, distributed.

**Materia Jueves 25 de Febrero**
*Entity–relationship model*
* Entidades y atributos: objetos basicos del ER Model , cada entidad tiene sus propios atributos que la describen. Para representar entidades se encierran en rectangulos y los atributos en circulos (existen distintos tipos de atributos).
* Composite attributes: Atributo que se divide en partes mas pequenas. Son utiles cuando necesitamos hacer una combinación de atributos que no se quieren manejar por separado.
* Multivalued attributes: Pueden tener diferentes o una lista de valores de la misma entidad (se repesentan encerreando en 2 circulos).
* Stored and derived attributes: En algunos 2 o mas valores de atributos estan relacionados, **Stored** -> atributo que tiene el valor, **Drived**-> atributo que depende de otro atributo para asignar un valor(circulo punteado).
* Null values: En algunos casos, una entidad particular puede no tener un valor aplicable para algún atributo.
* Key attributes: Atributos que nos permiten garantizar que NO existen instancias o registros con la misma información (se encierra y se subraya).
* Cuando se habla de un entity type son entidades que normalmente tienen uno o mas atributos que son distintos de todas las demas entidades.
* Values Sets (domains) of attributes: Rango de posibles valore que pueden ser asociados a un atributo de una instancia especifica.