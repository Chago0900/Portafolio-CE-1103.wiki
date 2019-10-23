Welcome to the Portafolio-CE-1103 wiki!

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
















