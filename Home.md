
                                          BASE DE DATOS

Colección de piezas de datos relacionados
Representando y capturando información del mundo empresarial real
Colecta y mantiene la gestión de datos necesaria en la empresa
Soporta las actividades de la empresa y continuamente es actualizada


                          MODELO ENTIDAD-INTERRELACION
De los modelos semánticos (= conceptuales) el modelo Entidad-Interrelación es de más amplia aceptación y al cual se le suele dar soporte en la mayoría de la herramientas CASE
Una de las mayores dificultades que existen al diseñar una base de datos, es que el diseñador la concibe pensando en el modelo de datos con el que va a trabajar la máquina. Esto lleva consigo perder la visión general (= conceptual) del problema, quedando el diseño influido (= contaminado) por cuestiones de implementación, de modo que el diseño es inválido cuando se implanta la base de datos en otro Sistema de Gestión.

                          DATABASE MANAGEMENT SYSTEMS (DBMS)
Soportes para " Sistema de Gestión de Base de datos. " En definitiva, un DBMS es un programa de base de datos. Técnicamente hablando, es un sistema de software que utiliza un método estándar de catalogación , recuperación y ejecutar consultas en los datos . El DBMS gestiona los datos entrantes , organiza , y proporciona formas para que los datos sean modificados o extraídos por los usuarios u otros programas .





Software que realiza las tareas de mantenimiento de la base de datos
•	Define la estructura de almacenamiento de los datos
•	Provee métodos de manipulación de datos
•	Provee seguridad para acceso de datos no autorizados

MODELO DE DATOS:
Modelo conceptual: Alto nivel, usando para entender requerimientos

Modelo lógico: Representación lógica de datos
Modelo físico: 
Descripción de los formatos de registro y estructuras
Básicamente es la construcción del modelo físico propiamente dicho, mediante el Lenguaje Estructurado de consultas SQL Structure Query Language.
La simbología que se indica en abreviaturas a un lado de las funciones corresponde a la metodología empleada en el ambiente de base de datos relacionales

MODELO ER:
Es una herramienta para el modelado de datos que permite representar las entidades relevantes de un sistema de información así como sus interrelaciones y propiedades.

Entidad   
Representa una “cosa” u "objeto" del mundo real con existencia independiente, es decir, se diferencia únicamente de otro objeto o cosa, incluso siendo del mismo tipo, o una misma entidad.

Ejem: Estudiante, Cliente, Curso.


Relación:
Describe cierta dependencia entre entidades o permite la asociación de las mismas.
Ejem: Curso-Sección

Atributos: 
Los atributos son las características que definen o identifican a una entidad. Estas pueden ser muchas, y el diseñador solo utiliza o implementa las que considere más relevantes.
En un conjunto de entidades del mismo tipo, cada entidad tiene valores específicos asignados para cada uno de sus atributos, de esta forma, es posible su identificación unívoca.
Ejem: nombre, apellido del estudiante, edad , código, dni, etc.

DOM:
El DOM es la estructura de objetos que genera el navegador cuando se carga un documento y se puede alterar mediante Javascript para cambiar dinámicamente los contenidos y aspecto de la página.
Realmente es una estructura jerárquica donde existen varios objetos y unos dependen de otros. 
 

es una tecnología para interactuar con objetos HTML, XHTML y XML. La idea detrás de DOM es poder modificar el HTML de una página web de forma dinámica mediante uso de la librería Javascript.
DOM permite a los programadores web acceder y manipular las páginas XHTML como si fueran documentos XML. De hecho, DOM se diseñó originalmente para manipular de forma sencilla los documentos XML.

API
Una API (Aplication Programming Interface) es una serie de servicios o funciones que el Sistema Operativo ofrece al programador, como por ejemplo, imprimir un carácter en pantalla, leer el teclado, etc.
Las API son valiosas porque permiten hacer uso de funciones ya existentes en otro software, reutilizando así código que se sabe que está probado y que funciona correctamente.


El DOM es un API de programación para documentos. Guarda una gran similitud con la estructura del documento al que modeliza.


Existen 4 tipos de DOM:
•	Tipo DOMString
•	Tipo DOMTimeStamp
•	Tipo DOMUserData
•	Tipo DOMObject



DOM en HTML
Esta sección extiende el Núcleo del Nivel 1 del API para describir objetos y métodos específicos de documentos HTML. En general, la funcionalidad necesaria para manipular estructuras jerárquicas de documentos, elementos y atributos se encontrará en la sección sobre el núcleo; la funcionalidad que dependa de elementos específicos definidos en HTML se encontrará en esta sección.
Fines del DOM en HTML
-Especializar y añadir funcionalidad relacionada con documentos y elementos HTML.
-Tratar de resolver asuntos de compatibilidad con el "Nivel 0 del DOM".
-Proporcionar mecanismos convenientes, siempre que sea apropiado, para operaciones comunes y frecuentes en documentos HTML.

Métodos de DOM HTML
•	getElementById (Identificador)
(DOM Núcleo: Método de Document) Devuelve el nodo Elemento cuyo id es Identificador.
•	getElementsByTagName (Nombre)
(DOM Núcleo: Método de Document) Devuelve una lista ordenada de todos los nodos Element que tengan como nombre de etiqueta Nombre.
•	createElement (Tipo)
(DOM Núcleo: Método de Document) Crea un nodo tipo Element del tipo especificado en Tipo.
•	createTextNode (Cadena)
(DOM Núcleo: Método de Document) Crea un nodo tipo Text con el valor Cadena.
•	appendChild (nuevoNodo)
(DOM Núcleo: Método de Node) Añade el nodo nuevoNodo al final del conjunto de hijos del nodo al que se aplica.
•	removeChild (Nodo)
(DOM Núcleo: Método de Node) Retira Nodo del conjunto de hijos del nodo al que se aplica.
•	attributes
(DOM Núcleo: Atributo de Node) Devuelve un conjunto desordenado de atributos del nodo dado.
•	getNamedItem (Nombre)
(DOM Núcleo: Método de NamedNodeMap) Obtiene el valor del atributo especificado por Nombre.
•	value
(DOM Núcleo: Atributo de Attr) Devuelve la cadena del valor del atributo.
•	getAttribute (Nombre)
(DOM Núcleo: Método de Element) Devuelve el valor del atributo Nombre.
•	setAttribute (Nombre, Valor)
(DOM Núcleo: Método de Element) Añade al elemento un nuevo atributo Nombre, estableciendo Valor.
•	images
(DOM HTML: Atributo de HTMLDocument) El conjunto ordenado de elementos HTMLImageElement del documento.
•	className
(DOM HTML: Atributo de HTMLElement) El valor asignado al atributo class del elemento.
•	elements
(DOM HTML: Atributo de HTMLFormElement) Devuelve el conjunto ordenado de elementos de control del formulario al que se aplica.
•	value
(DOM HTML: Atributo de HTMLInputElement) El contenido del control de formulario correspondiente.
•	src
(DOM HTML: Atributo de HTMLImageElement) El URI del origen de la imagen.
•	width
(DOM HTML: Atributo de HTMLImageElement) La anchura del elemento.
•	height
(DOM HTML: Atributo de HTMLImageElement) La altura del elemento.
•	insertRow (Número)
(DOM HTML: Método de HTMLTableSectionElement) Inserta en la sección una fila vacía antes de la fila que ocupa el lugar Número.
•	deleteRow (Número)
(DOM HTML: Método de HTMLTableSectionElement) Elimina de la sección la fila que ocupa el lugar Número.
•	insertCell (Número)
(DOM HTML: Método de HTMLTableRowElement) Inserta una celda en la fila antes de la celda que ocupa el lugar Número.









