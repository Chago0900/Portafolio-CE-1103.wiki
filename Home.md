Welcome to the The Best Portafolio-CE-1103 wiki ever!
Conceptos Básicos en la Programación Orientada a Objetos
Objeto:
Se caracteriza por dos cosas:  
• Cualidades  
• Comportamientos  
Todos los objetos son referencias  

Abtracción:  
Tomar algo complicado y expresarlo en términos propios // Modelar en base a conceptos básicos  

Encapsulamiento:  
Privar los atributos de ser cambiados, solo leídos  
• Todos los atributos de los objetos deben ser private  

Modificadores de acceso:  
• Public:  
• Private:  
• Protected:  
• Friendly… nada:

Overload:  
Dos métodos con el mismo nombre, pero diferentes parámetros  

Código:  
Crear clases que sirvan de “molde” para crear objetos en la clase principal con aquellos atributos. Clases = Moldes de los objetos  

Agregar todo

* * *

##     Árboles B

* Son árboles n-arios (Pueden tener más de 2 hijos.
* Optimizados para estar almacenados en el disco. Los árboles vistos hasta el momento asumen que están en memoria completamente.  
⮕ No es factible si hay muchos datos.
* El problema de tener una estructura en disco es la latencia asociada a estos.
* Los discos son sumamente lentos en comparación a la memoria principal.
* Los B-trees están optimizados para no tenes tantas operaciones en el disco.
* Un B-tree gráficamente:
* Los B-trees reducen la profundidad del árbol.
* Siempre está balanceado.
* Los nodos se llaman páginas.
* La excepción de la raíz, los nodos siempre están medio llenos.
* Un B-tree de orden m tiene las siguientes características.  
⮕ Todas las hojas están en el mismo nivel  
⮕ Todos los nodos tienen a lo sumo m ramas (y m-1 llaves)  
⮕ Como mínimo cada nodo (excepto la raíz) tiene al menos m/2 ramas  

![B-Tree](https://static.javatpoint.com/ds/images/b-tree.png)


###     Árboles de Expresión

* Una expresión una secuencia de "tokens" (componentes léxicos que siguen una estructura específica)
⮕ operadores / palabras clave...   
* Un árbol de expresión es un árbol binario con las siguientes propiedades:
⮕ Cada hoja es un operando  
⮕ Cada raíz son operadores  
⮕ Cada subárbol es una subexpresión  
* Los compiladores usan árboles de  expresión extensamente

###       a * (b + c) + d

![](http://www.it.uc3m.es/java/2012-13/units/arboles/guides/2/img/ast_tree.jpg)

* Para convertir el árbol a expresión, simplemente se debe recorrer el árbol con alguna de las siguientes formas:   
⮕ Infijo (hijo izq, raíz, hijo derecho)   
⮕ Postfijo (izquierdo, derecha, raíz)   
⮕ Prefijo (raíz, izquierdo, derecho)

###      ((a+b) * (c-d))

![](https://users.dcc.uchile.cl/~bebustos/apuntes/cc30a/Estructuras/arbolExpresiones.gif)
     


## Estructuras de datos generales

* Los grafos son estructuras de datos generales aplicables en muchas áreas como 
⮕ Sociología  
⮕ Química  
⮕ Geografía  
⮕ Criminología  

* Un grafo G agrupa entidades ue representan conceptos
* Se compone de vértices / nodos que representan cada entidad y de aristas / arcos que representan relaciones entre los nodos

![](http://www.hci.uniovi.es/Products/DSTool/images/grafos/estructura1.gif)

* Un grupo puede ser dirigido o no dirigido. El ejemplo anterior es un grafo no dirigido. El siguiente es un grafo dirigido

![](http://www.hci.uniovi.es/Products/DSTool/images/grafos/estructura2.gif)


* Los arcos pueden tener magnitud, creando un grafo con peso

![](http://matematicasparacomputadora.weebly.com/uploads/1/3/9/6/13968799/7283403.png?388)


* El grado de un nodo es la cantidad de conexiones en las que participa. Por ejemplo: v1 = 2
* En un grafo dirigido hay garfo saliente y entrante

* Un camino P = {v0, v1, v2,...vn} es el conjunto de vértices que conectan v0 ⮕ vn
* Un ciclo es un camino que empieza y terminan en el mismo nodo
* Un grafo es acíclico si no tiene ciclos
* Un DAG (Directed aclyclic graph) es un nodo dirigido sin ciclos.


### Cómo se implementa un grafo?

* Hay dos formas :  
⮕ Matriz de adyacencia  
⮕ Listas de adyacencia  

### Matriz de adyacencia

* Dado un grafo de n vértices, se construye una matriz de n x n donde cada elemento aij tiene uno de los elementos de los siguientes valores:
⮕ 1 si hay arco ai - aj  
⮕ 0 en caso contrario  

![](http://1.bp.blogspot.com/_GGEsIjhj-Ro/S--QDhMNeHI/AAAAAAAAADI/6t1bWnnBQq4/s320/Matriz+Adyacentes.jpg)

* Una lista de adyacencia es una lista enlazada donde cada elemento es un nod de grafo. Cada elemento tiene una lista con sus conexiones

![](https://upload.wikimedia.org/wikipedia/commons/6/6f/Listas_de_adyacencia.jpg)


### Cómo se recorre un grafo?

* Se recorre desde un nodo específico y hasta recorrer todos los nodos alcanzables

⮕ Recorrido por anchura (FiFo) : 

![](https://pazmorales.files.wordpress.com/2014/06/imagen-1.png)

⮕ Recorrido por profundidad (LiFo) : 

![](https://pazmorales.files.wordpress.com/2014/06/imagen-2.png)





## La ruta más corta entre un nodo y el resto

* Es uno de los problemas más comunes de grafos
* Edgar Dijsktra propone un algoritmo que calcula la ruta más corta
⮕ Grafo con peso  
⮕ Grafo dirigido  

![Distancia entre nodos de un grafo](https://lamdiscreta.files.wordpress.com/2011/12/1.jpg)

### Pasos

* Asignar a todos los nodos infinitos menos al inicial

⮕ A: null  
⮕ B: infinito  
⮕ C: infinito  
⮕ D: infinito  
⮕ E: infinito  

* Calcular el valor a todos los nodos a partir de A

⮕ A: null  
⮕ B: 8
⮕ C: infinito  
⮕ D: 7
⮕ E: infinito  
⮕ F: infinito

* Seleccionar el nodo menor y nos movemos a este. Se recalculan usando el nuevo nodo como "puente". (Calcular la ruta más corta al nodo)(El mayor es infinito)

⮕ A: null  
⮕ B: 8
⮕ C: 10  
⮕ D: 7
⮕ E: 11
⮕ F: infinito  (Siempre va a a ser mayor a los demás)

* Se sigue seleccionando el menor no visitado y se recalcula


