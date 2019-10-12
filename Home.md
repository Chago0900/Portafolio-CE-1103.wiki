Welcome to the Portafolio-CE-1103 wiki!

Agregar todo

* * *

###     Árboles B

* Son árboles n-arios (Pueden tener más de 2 hijos.
* Optimizados para estar almacenados en el disco. Los árboles vistos hasta el momento asumen que están en memoria completamente.
⮕ No es factible si hay muchos datos.
* El problema de tener una estructura en disco es la laytencia asociada a estos.
* Los discos son sumamente lentos en comparación a la memoria principal.
* Los B-trees están optimizados para no tenes tantas operaciones en el disco.
* Un B-tree gráficamente:
* Los B-trees reducen la profundidad del árbol.
* Siempre está balanceado
* Los nodos se llaman páginas
* La excepción de la raíz, los nodos siempre están medio llenos
* Un B-tree de orden m tiene las siguientes características
⮕ Todas las hojas están en el mismo nivel
⮕ Todos los nodos tienen a lo sumo m ramas (y m-1 llaves)
⮕ Como mínimo cada nodo (excepto la raíz) tiene al menos m/2 ramas
![B-Tree](https://www.google.com/imgres?imgurl=https%3A%2F%2Fstatic.javatpoint.com%2Fds%2Fimages%2Fb-tree.png&imgrefurl=https%3A%2F%2Fwww.javatpoint.com%2Fb-tree&docid=w36es0sTURhGxM&tbnid=aFdpMTCNFf4lFM%3A&vet=10ahUKEwjQmubZtZXlAhVRdt8KHU0SD-IQMwhAKAMwAw..i&w=1286&h=518&bih=763&biw=1536&q=b-tree&ved=0ahUKEwjQmubZtZXlAhVRdt8KHU0SD-IQMwhAKAMwAw&iact=mrc&uact=8)