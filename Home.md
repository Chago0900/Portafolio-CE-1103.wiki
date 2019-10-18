Welcome to the Portafolio-CE-1103 wiki!

Agregar todo

* * *

###     Árboles B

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

##       a * (b + c) + d

![](data:image/png;base64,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)

* Para convertir el árbol a expresión, simplemente se debe recorrer el árbol con alguna de las siguientes formas:
⮕ Infijo (hijo izq, raíz, hijo derecho)   
⮕ Postfijo (izquierdo, derecha, raíz)   
⮕ Prefijo (raíz, izquierdo, derecho)

     

